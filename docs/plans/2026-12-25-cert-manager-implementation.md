# cert-manager — plan wdrożenia

> **Dla agentów:** WYMAGANY SUB-SKILL: użyj `superpowers:subagent-driven-development`
> albo `superpowers:executing-plans`. Kroki mają składnię checkboxów (`- [ ]`).

**Cel:** Zastąpić ręcznie wystawiany certyfikat `*.dev.home` (SealedSecret
`dev-home-default-certificate`) certyfikatem wystawianym i odnawianym przez
cert-managera, z alertem przy nieudanym odnowieniu i bez zmiany zaufania u żadnego
konsumenta.

**Architektura:** cert-manager z oficjalnego chartu OCI jako HelmRelease
(`cert-manager-release`); osobna Kustomization `cert-manager-config` z kluczem
pośredniego CA (SealedSecret), `ClusterIssuer` typu CA i `Certificate` Traefika.
Pośrednie CA jest podpisane offline przez istniejące `jabbas-ca` i ograniczone do
`dev.home`. Migracja Traefika w trzech krokach: obok → przełączenie → sprzątanie.

**Stack:** Flux CD (Kustomization, HelmRelease, HelmRepository OCI), cert-manager,
Sealed Secrets, Traefik, VictoriaMetrics operator (konwersja `ServiceMonitor` /
`PrometheusRule`), OpenSSL 3 (ceremonia na Macu).

**Design:** `docs/plans/2026-12-25-cert-manager-design.md` (tam uzasadnienia; tu tylko
wykonanie). Plan zakłada wariant **D3-B**. Przy wyborze A lub C patrz „Warianty
inne niż B" na końcu.

---

## Oznaczenia

- **[ZGODA]** — krok wymaga zgody/akcji Grzegorza: merge PR w tym repo, mutacja
  klastra spoza Gita, odczyt wartości Secretu, ceremonia z kluczem roota.
- **[MAC]** — wykonuje Grzegorz na swoim Macu (klucz roota, `kubeseal`, `flux`).
- Bez oznaczenia — odczyty i praca w gałęzi, które Jarvis/implementer robi sam.

Uwagi środowiskowe:

- Na serwerze Jarvisa **nie ma `flux` ani `helm`**. Reconcile po merge'u: czekać na
  `interval: 1m` albo **[MAC]** `flux reconcile kustomization flux-system --namespace flux-system --with-source`.
- Jeśli lokalnie brakuje `helm`/`kustomize` dla `flux-local`, bramką renderowania
  jest workflow `validate` na PR (ten sam `flux-local test`).
- Każde polecenie `kubectl` z `--context admin@k8s`, czasownik na początku.
- Pliki tymczasowe tylko w `$TMPDIR/opencode/cert-manager/` (tworzone `mkdir -p`).
- Każdy PR z gałęzi `jarvis/<temat>`, `git push origin jarvis/<temat>`, `gh pr create`.

## Struktura plików

| Ścieżka | Odpowiedzialność | PR |
|---|---|---|
| `flux/infrastructure/sources/cert-manager.yaml` | HelmRepository OCI `cert-manager` | 1 |
| `flux/infrastructure/sources/kustomization.yaml` | wpis `cert-manager.yaml` | 1 |
| `flux/infrastructure/cert-manager/release/kustomization.yaml` | agregat + komentarz o niejawnej zależności od CRD | 1 |
| `flux/infrastructure/cert-manager/release/namespace.yaml` | ns `cert-manager`, PSA `restricted` | 1 |
| `flux/infrastructure/cert-manager/release/release.yaml` | HelmRelease `cert-manager` | 1 |
| `flux/infrastructure/cert-manager/release/prometheus-rule.yaml` | alerty W3 | 1 |
| `flux/cluster/infrastructure.yaml` | blok `cert-manager-release` (PR 1), `cert-manager-config` (PR 2) | 1, 2 |
| `flux/infrastructure/cert-manager/config/kustomization.yaml` | agregat | 2, 3 |
| `flux/infrastructure/cert-manager/config/jabbas-dev-home-ca.yaml` | SealedSecret: pośrednie CA (wynik `kubeseal`) | 2 |
| `flux/infrastructure/cert-manager/config/cluster-issuer.yaml` | `ClusterIssuer` `jabbas-dev-home-ca` | 2 |
| `flux/infrastructure/cert-manager/config/dev-home-wildcard-certificate.yaml` | `Certificate` `*.dev.home` | 3 |
| `flux/infrastructure/traefik/release-internal.yaml` | przełączenie `tlsStore` | 4 |
| `flux/infrastructure/traefik/dev-home-default-certificate.yaml` | **usunięty** | 5 |
| `flux/infrastructure/traefik/kustomization.yaml` | usunięty wpis | 5 |
| `AGENTS.md` | graf zależności + reguła TLS | 5 |

---

## Zadanie 0: Rozpoznanie (bez zmian)

Wynik zapisz w opisie PR 1 (sekcja „Rozpoznanie") — nie w repo.

- [ ] **Krok 1: Wersja Kubernetes**

```bash
kubectl version --context admin@k8s
```

Oczekiwane: `Server Version: v1.37.x`.

- [ ] **Krok 2: Obecny certyfikat Traefika — wystawca, ważność, nazwy, typ klucza**

```bash
mkdir -p $TMPDIR/opencode/cert-manager
openssl s_client -connect 10.1.200.1:443 -servername grafana.dev.home -showcerts </dev/null >$TMPDIR/opencode/cert-manager/before.txt 2>&1
openssl x509 -in $TMPDIR/opencode/cert-manager/before.txt -noout -subject -issuer -dates -ext subjectAltName
openssl x509 -in $TMPDIR/opencode/cert-manager/before.txt -noout -text
```

`openssl x509` czyta pierwszy certyfikat (liść) z pliku. Oczekiwane: `issuer=… CN=jabbas-ca`,
SAN `DNS:*.dev.home`. Zanotuj `notAfter` i algorytm klucza. **Jeśli `notAfter` < 60 dni
od dziś, poinformuj Grzegorza — Etap 2 ma pierwszeństwo.** Jeśli wystawcą nie jest
`jabbas-ca` (np. istnieje już jakieś pośrednie), zatrzymaj się: design D3 zakłada,
że liść jest podpisany bezpośrednio rootem.

- [ ] **Krok 3: Sekrety TLS spoza Git**

```bash
kubectl get secrets --all-namespaces --field-selector type=kubernetes.io/tls --context admin@k8s
```

Oczekiwane: `traefik-system/dev-home-default-certificate` oraz sekrety webhooków
operatorów (sealed-secrets, metallb, CloudNativePG, VictoriaMetrics, Tekton,
generated-secrets-operator). **Każdy inny wpis** = ręczny sekret nieznany
inwentaryzacji → dopisz go do tabeli w design (osobny commit) przed Etapem 2.

- [ ] **Krok 4: Webhooki w klastrze (do inwentaryzacji #8)**

```bash
kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations --context admin@k8s
```

- [ ] **Krok 5: Kto jest właścicielem `jabbas-ca` w `grafana`**

```bash
kubectl describe secret jabbas-ca --namespace grafana --context admin@k8s
```

Odczytaj adnotację `reflector.v1.k8s.emberstack.com/reflects` (`shared-secrets/jabbas-ca`
czy `internal-apps/jabbas-ca`). Zgłoś Grzegorzowi jako znalezisko do osobnej poprawki
w `flux-homeapps` — nie blokuje tego planu.

- [ ] **Krok 6: Nazwa serwisu kontrolera sealed-secrets (potrzebna w ceremonii)**

```bash
kubectl get services --namespace kube-system --context admin@k8s
```

Oczekiwane: serwis `sealed-secrets-controller`. Jeśli nazwa inna — popraw Zadanie 2 Krok 1.

- [ ] **Krok 7: Wersja chartu**

```bash
gh release list --repo cert-manager/cert-manager --limit 10
```

Wybierz najnowsze stabilne `vX.Y.Z` (bez `-alpha`/`-beta`/`-rc`). Sprawdź w tabeli
„Supported releases" (https://cert-manager.io/docs/releases/ — dla agenta: przez
`@webresearcher`), czy to wydanie wspiera Kubernetes 1.37. **Jeśli nie wspiera —
[ZGODA] Grzegorz decyduje**, czy instalujemy mimo to. Wpisz wersję jako
`<CERT_MANAGER_VERSION>` w Zadaniu 1 (z prefiksem `v`, np. `v1.2.3` — tagi chartu
cert-managera mają `v`).

- [ ] **Krok 8: Klucze wartości chartu w wybranej wersji**

```bash
gh api 'repos/cert-manager/cert-manager/contents/deploy/charts/cert-manager/values.yaml?ref=<CERT_MANAGER_VERSION>' -H 'Accept: application/vnd.github.raw' --output $TMPDIR/opencode/cert-manager/values.yaml
grep -nE '^(crds|global|replicaCount|enableCertificateOwnerRef|extraArgs|resources|prometheus|webhook|cainjector|startupapicheck):' $TMPDIR/opencode/cert-manager/values.yaml
grep -nE '^  (enabled|keep|leaderElection|servicemonitor):' $TMPDIR/opencode/cert-manager/values.yaml
```

Oczekiwane: wszystkie klucze użyte w `release.yaml` istnieją (`crds.enabled`,
`crds.keep`, `global.leaderElection.namespace`, `replicaCount`,
`enableCertificateOwnerRef`, `extraArgs`, `resources`, `prometheus.servicemonitor.enabled`,
`webhook.replicaCount`, `webhook.resources`, `cainjector.replicaCount`,
`cainjector.resources`, `startupapicheck.resources`). Brak któregoś = zatrzymaj się
i dostosuj `release.yaml`. Jeśli chart ma `values.schema.json`, `flux-local`
dodatkowo wychwyci literówki.

- [ ] **Krok 9: Bramka decyzyjna [ZGODA]**

Grzegorz rozstrzyga D3 (A / B / C) i potwierdza dostęp do klucza roota. Bez tego
Zadanie 1 można wykonać (nie zależy od klucza), Zadania 2+ nie.

---

## Zadanie 1 (PR 1): cert-manager-release

Gałąź: `jarvis/cert-manager-release`.

- [ ] **Krok 1: HelmRepository**

`flux/infrastructure/sources/cert-manager.yaml`:

```yaml
---
apiVersion: source.toolkit.fluxcd.io/v1
kind: HelmRepository
metadata:
  name: cert-manager
  namespace: flux-system
spec:
  interval: 24h
  type: oci
  url: oci://quay.io/jetstack/charts
```

W `flux/infrastructure/sources/kustomization.yaml` dopisz na końcu listy `resources`:

```yaml
  - cert-manager.yaml
```

- [ ] **Krok 2: Namespace**

`flux/infrastructure/cert-manager/release/namespace.yaml`:

```yaml
---
apiVersion: v1
kind: Namespace
metadata:
  name: cert-manager
  labels:
    # Chart cert-managera (controller, webhook, cainjector, startupapicheck)
    # spelnia PSA restricted: non-root, seccomp RuntimeDefault,
    # allowPrivilegeEscalation false. Naruszenie = glosny blad instalacji.
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

- [ ] **Krok 3: HelmRelease**

`flux/infrastructure/cert-manager/release/release.yaml` (wstaw wersję z Zadania 0 Krok 7):

```yaml
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: cert-manager
  namespace: cert-manager
spec:
  interval: 30m
  timeout: 15m
  releaseName: cert-manager

  install:
    remediation:
      retries: 3

  upgrade:
    remediation:
      retries: 3

  chart:
    spec:
      chart: cert-manager
      version: "<CERT_MANAGER_VERSION>"
      reconcileStrategy: ChartVersion
      sourceRef:
        kind: HelmRepository
        name: cert-manager
        namespace: flux-system

  values:
    crds:
      # CRD renderowane przez chart, wiec Helm je tez aktualizuje ...
      enabled: true
      # ... i zostawia przy uninstallu/remediacji (helm.sh/resource-policy: keep),
      # razem ze wszystkimi Certificate i ClusterIssuer.
      keep: true

    global:
      leaderElection:
        # Domyslnie kube-system; wszystkie obiekty komponentu trzymamy u siebie.
        namespace: cert-manager

    # Jedna replika kazdego komponentu, bez PodDisruptionBudget: certyfikaty
    # 90 dni z odnowieniem 30 dni przed koncem, wiec minuty niedostepnosci przy
    # restarcie wezla niczego nie psuja, a PDB przy 1 replice blokowalby
    # drenowanie wezla przy aktualizacji Talosa.
    replicaCount: 1

    # Skasowanie Certificate nie kasuje jego Secretu: przy wycofaniu Traefik
    # dalej serwuje certyfikat do konca waznosci.
    enableCertificateOwnerRef: false

    extraArgs:
      # Bez ingress-shim: adnotacje cert-manager.io/* na Ingressach nic nie robia.
      # Jedyna droga do certyfikatu to jawny Certificate (design D5).
      - --controllers=*,-ingress-shim

    resources:
      requests:
        cpu: 10m
        memory: 64Mi
      limits:
        memory: 256Mi

    webhook:
      replicaCount: 1
      resources:
        requests:
          cpu: 10m
          memory: 32Mi
        limits:
          memory: 128Mi

    cainjector:
      replicaCount: 1
      resources:
        requests:
          cpu: 10m
          memory: 64Mi
        limits:
          memory: 256Mi

    startupapicheck:
      resources:
        requests:
          cpu: 10m
          memory: 32Mi
        limits:
          memory: 64Mi

    # Scrapowane przez vmagent: VictoriaMetrics operator konwertuje ServiceMonitor
    # (konwerter wlaczony, vmagent selectAllByDefault). CRD pochodzi z
    # prometheus-operator-crds w Kustomization victoria-metrics - patrz komentarz
    # w kustomization.yaml tego katalogu.
    prometheus:
      enabled: true
      servicemonitor:
        enabled: true
```

- [ ] **Krok 4: Alerty**

`flux/infrastructure/cert-manager/release/prometheus-rule.yaml`:

```yaml
---
# Nieudane odnowienie nie moze przejsc po cichu. Konwertowane przez
# VictoriaMetrics operator na VMRule; trafia do istniejacego Alertmanagera.
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: cert-manager
  namespace: cert-manager
spec:
  groups:
    - name: cert-manager
      rules:
        - alert: CertManagerCertificateNotReady
          expr: max by (namespace, name) (certmanager_certificate_ready_status{condition="False"}) == 1
          for: 15m
          labels:
            severity: warning
          annotations:
            summary: "Certificate {{ $labels.namespace }}/{{ $labels.name }} nie jest Ready od 15 minut"
            description: "kubectl describe certificate {{ $labels.name }} --namespace {{ $labels.namespace }}"
        - alert: CertManagerCertificateExpiringSoon
          # renewBefore to 30 dni, wiec ponizej 14 dni odnowienie zawodzi od ponad 2 tygodni.
          expr: (min by (namespace, name) (certmanager_certificate_expiration_timestamp_seconds) - time()) < 14 * 24 * 3600
          for: 1h
          labels:
            severity: critical
          annotations:
            summary: "Certificate {{ $labels.namespace }}/{{ $labels.name }} wygasa za mniej niz 14 dni"
            description: "Odnowienie nie dziala. Sprawdz CertificateRequest i logi deployment/cert-manager."
        - alert: CertManagerMetricsAbsent
          # Bez metryk dwa powyzsze alerty milkna razem z cert-managerem.
          expr: absent(up{namespace="cert-manager"} == 1)
          for: 30m
          labels:
            severity: warning
          annotations:
            summary: "Brak metryk cert-managera od 30 minut"
            description: "Sprawdz pody w namespace cert-manager i ServiceMonitor/VMServiceScrape."
```

- [ ] **Krok 5: Agregat**

`flux/infrastructure/cert-manager/release/kustomization.yaml`:

```yaml
---
# Niejawna zaleznosc od victoria-metrics: CRD PrometheusRule (ponizej) i
# ServiceMonitor (z chartu) instaluje prometheus-operator-crds w Kustomization
# victoria-metrics. Celowo bez dependsOn - nie wiazemy kazdej zmiany
# cert-managera ze zdrowiem calego lancucha monitoringu. Na swiezym klastrze
# apply tego zestawu pada na "no matches for kind PrometheusRule", HelmRelease
# nie powstaje, a Flux ponawia co interval, az CRD sie pojawia.
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - namespace.yaml
  - release.yaml
  - prometheus-rule.yaml
```

- [ ] **Krok 6: Blok w grafie**

Dopisz na końcu `flux/cluster/infrastructure.yaml`:

```yaml

# cert-manager rozdzielony na release i config (wzor metallb/tekton): ClusterIssuer
# i Certificate wymagaja CRD i dzialajacego webhooka. wait: true czeka na Ready
# HelmRelease, a ta na Job startupapicheck - to jest bramka "webhook odpowiada".
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: cert-manager-release
  namespace: flux-system
spec:
  interval: 1m0s
  timeout: 10m0s
  wait: true
  prune: true
  sourceRef:
    kind: GitRepository
    name: flux-system
  path: ./flux/infrastructure/cert-manager/release
  dependsOn:
    - name: sources
```

- [ ] **Krok 7: Walidacja lokalna**

```bash
yamllint .
```

Oczekiwane: brak błędów (`error`) w nowych plikach; ostrzeżenia `line-length` tylko
w istniejących SealedSecretach.

```bash
kustomize build flux/infrastructure/cert-manager/release
kustomize build flux/infrastructure/sources
```

Oczekiwane: pierwszy wypisuje Namespace, HelmRelease, PrometheusRule; drugi zawiera
`name: cert-manager` z `type: oci`.

```bash
kubectl apply --dry-run=client -f flux/infrastructure/cert-manager/release/namespace.yaml
```

Oczekiwane: `namespace/cert-manager created (dry run)`.

```bash
uvx flux-local test --enable-helm --path flux/cluster --sources flux-system
```

Oczekiwane: wszystkie testy `PASSED`, wśród nich `cert-manager-release` oraz
HelmRelease `cert-manager`; liczba zebranych elementów większa niż przed zmianą.
Jeśli lokalnie brak `helm`/`kustomize` — bramką jest workflow `validate` na PR.

- [ ] **Krok 8: Commit, push, PR**

```bash
git add flux/infrastructure/sources/cert-manager.yaml flux/infrastructure/sources/kustomization.yaml flux/infrastructure/cert-manager/release flux/cluster/infrastructure.yaml
git commit -m "feat(cert-manager): install cert-manager release with alerts"
git push origin jarvis/cert-manager-release
gh pr create --title "feat(cert-manager): install cert-manager release" --body-file $TMPDIR/opencode/cert-manager/pr1-body.md
```

Opis PR: wynik Zadania 0 + link do design. **[ZGODA] merge: Grzegorz** po zielonym `validate`.

- [ ] **Krok 9: Weryfikacja na klastrze (po merge'u i reconcile)**

```bash
kubectl get kustomization cert-manager-release --namespace flux-system --context admin@k8s
kubectl get helmrelease --namespace cert-manager --context admin@k8s
```

Oczekiwane: obie `READY True`.

```bash
kubectl get pods --namespace cert-manager --context admin@k8s
```

Oczekiwane: `cert-manager-…`, `cert-manager-webhook-…`, `cert-manager-cainjector-…`
po jednym, `Running`; Job `startupapicheck` `Completed` albo już usunięty przez
politykę hooka.

```bash
kubectl get crd --context admin@k8s
```

Oczekiwane: 6 CRD z `cert-manager.io` (`certificates`, `certificaterequests`,
`issuers`, `clusterissuers`, `orders.acme`, `challenges.acme`).

```bash
kubectl get crd certificates.cert-manager.io --output 'jsonpath={.metadata.annotations.helm\.sh/resource-policy}' --context admin@k8s
```

Oczekiwane: `keep`.

```bash
kubectl get leases --namespace cert-manager --context admin@k8s
kubectl get deployment cert-manager --namespace cert-manager --output 'jsonpath={.spec.template.spec.containers[0].args}' --context admin@k8s
```

Oczekiwane: leasy leader election w `cert-manager`; argumenty zawierają
`--controllers=*,-ingress-shim`.

```bash
kubectl get servicemonitor,prometheusrule --namespace cert-manager --context admin@k8s
kubectl get vmservicescrape,vmrule --namespace cert-manager --context admin@k8s
```

Oczekiwane: po jednym obiekcie każdego rodzaju (drugi wiersz = konwersja zadziałała).

```bash
kubectl get --raw '/api/v1/namespaces/victoria-metrics/services/vmselect-ingress:8481/proxy/select/0/prometheus/api/v1/query?query=up%7Bnamespace%3D%22cert-manager%22%7D' --context admin@k8s
```

Oczekiwane (po kilku minutach scrapowania): `"status":"success"` i wynik z wartością
`"1"`. Pusty wynik = alert `CertManagerMetricsAbsent` miałby rację — diagnozuj
`VMServiceScrape` przed przejściem dalej. Nazwy metryk `certmanager_certificate_*`
pojawią się dopiero po utworzeniu pierwszego `Certificate` (Zadanie 4).

**Kryterium sukcesu Etapu 1a:** wszystko powyżej zgodne, żadnych zmian w działaniu
Traefika (cert-manager niczego jeszcze nie wystawia).

**Rollback 1a:** [ZGODA] revert PR 1. Flux przytnie HelmRelease → `helm uninstall`;
CRD zostają (`keep`). Nic od nich nie zależy. Pełne usunięcie CRD tylko ręcznie,
[ZGODA]: `kubectl delete crd certificates.cert-manager.io certificaterequests.cert-manager.io issuers.cert-manager.io clusterissuers.cert-manager.io orders.acme.cert-manager.io challenges.acme.cert-manager.io --context admin@k8s`.

---

## Zadanie 2 [MAC] [ZGODA]: ceremonia pośredniego CA

Wykonuje **wyłącznie Grzegorz** — wymaga klucza prywatnego `jabbas-ca`. Katalog
roboczy na **lokalnym dysku Maca**, nigdy w workspace Jarvisa (NFS). Wymagany
OpenSSL 3.x (`openssl version`; LibreSSL z macOS — użyj OpenSSL z Homebrew).

- [ ] **Krok 1: Katalog roboczy i publiczny klucz sealed-secrets**

```bash
WORKDIR=$(mktemp -d) && cd "$WORKDIR" && umask 077
cp ~/Projects/container-registry/roles/prepare-os/files/jabbas-ca.crt .
kubeseal --fetch-cert --controller-name sealed-secrets-controller --controller-namespace kube-system > sealed-secrets.pem
```

- [ ] **Krok 2: Klucz i CSR pośredniego**

```bash
openssl ecparam -name secp384r1 -genkey -noout -out intermediate.key
openssl req -new -key intermediate.key -subj "/C=PL/O=Jabbas/CN=jabbas-dev-home-ca" -out intermediate.csr
cat > intermediate.ext <<'EOF'
basicConstraints = critical, CA:TRUE, pathlen:0
keyUsage = critical, keyCertSign, cRLSign
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always
nameConstraints = critical, permitted;DNS:dev.home, excluded;IP:0.0.0.0/0.0.0.0, excluded;IP:0:0:0:0:0:0:0:0/0:0:0:0:0:0:0:0
EOF
```

`permitted;DNS:dev.home` dopuszcza `dev.home` i wszystkie poddomeny; wykluczenie
całych przestrzeni IPv4/IPv6 zabrania SAN-ów z adresami IP.

- [ ] **Krok 3: Podpis rootem — ważność do 2033-11-24**

```bash
DAYS=$(( ( $(date -j -f %Y-%m-%d 2033-11-24 +%s) - $(date +%s) ) / 86400 ))
openssl x509 -req -in intermediate.csr -CA jabbas-ca.crt -CAkey <ŚCIEŻKA_KLUCZA_JABBAS_CA> -set_serial 0x$(openssl rand -hex 16) -days "$DAYS" -sha512 -extfile intermediate.ext -out intermediate.crt
```

- [ ] **Krok 4: Weryfikacja pośredniego**

```bash
openssl verify -CAfile jabbas-ca.crt intermediate.crt
openssl x509 -in intermediate.crt -noout -enddate
openssl x509 -in intermediate.crt -noout -ext basicConstraints,keyUsage,nameConstraints
```

Oczekiwane: `intermediate.crt: OK`; `notAfter=Nov 2x … 2033 GMT` (nie później niż
root); `CA:TRUE, pathlen:0`; `Certificate Sign, CRL Sign`; `Permitted: DNS:dev.home`,
`Excluded: IP:0.0.0.0/0.0.0.0, IP:::/::`.

- [ ] **Krok 5: Test negatywny ograniczeń nazw (NAJPIERW)**

```bash
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -keyout test.key -subj "/CN=test" -out test.csr
printf 'subjectAltName = DNS:evil.example.com\n' > bad.ext
openssl x509 -req -in test.csr -CA intermediate.crt -CAkey intermediate.key -set_serial 1 -days 1 -extfile bad.ext -out bad.crt
openssl verify -CAfile jabbas-ca.crt -untrusted intermediate.crt bad.crt
```

Oczekiwane: **błąd** `permitted subtree violation`. Jeśli przechodzi `OK` —
ograniczenia nie działają; zatrzymaj się, nie seal'uj.

- [ ] **Krok 6: Test pozytywny**

```bash
printf 'subjectAltName = DNS:*.dev.home\n' > good.ext
openssl x509 -req -in test.csr -CA intermediate.crt -CAkey intermediate.key -set_serial 2 -days 1 -extfile good.ext -out good.crt
openssl verify -CAfile jabbas-ca.crt -untrusted intermediate.crt good.crt
```

Oczekiwane: `good.crt: OK`.

- [ ] **Krok 7: Secret i SealedSecret**

```bash
cat intermediate.crt jabbas-ca.crt > ca-chain.crt
kubectl create secret tls jabbas-dev-home-ca --namespace cert-manager --cert=ca-chain.crt --key=intermediate.key --dry-run=client --output yaml > ca-secret.yaml
kubeseal --cert sealed-secrets.pem --format yaml < ca-secret.yaml > sealed.yaml
```

`tls.crt` = pośredni, potem root (kolejność wymagana przez CA Issuer; root dodany,
żeby `ca.crt` wystawianych sekretów wskazywał `jabbas-ca`). Zakres domyślny
`strict` (nazwa + namespace) — celowo nie `cluster-wide`.

- [ ] **Krok 8: Do repo trafia tylko zaszyfrowana wersja**

Skopiuj `sealed.yaml` do
`flux/infrastructure/cert-manager/config/jabbas-dev-home-ca.yaml` w gałęzi
`jarvis/cert-manager-config` (zaszyfrowana treść może leżeć na NFS) i dodaj na początku
pliku:

```yaml
---
# Klucz posredniego CA "jabbas-dev-home-ca" (ECDSA P-384), podpisanego offline
# przez jabbas-ca; nameConstraints: tylko dev.home, bez adresow IP; wazny do
# 2033-11-24. tls.crt = posredni + root. Ceremonia i uzasadnienie:
# docs/plans/2026-12-25-cert-manager-design.md (D3).
```

```bash
grep -c 'BEGIN' flux/infrastructure/cert-manager/config/jabbas-dev-home-ca.yaml
```

Oczekiwane: `0` (żadnego PEM w jawnej postaci).

- [ ] **Krok 9: Sprzątanie plaintextu**

```bash
cd ~ && rm -rf "$WORKDIR"
```

Kopia zapasowa klucza pośredniego nie jest potrzebna (design D3).

---

## Zadanie 3 (PR 2): ClusterIssuer i cert-manager-config

Gałąź: `jarvis/cert-manager-config` (z plikiem SealedSecret z Zadania 2).

- [ ] **Krok 1: ClusterIssuer**

`flux/infrastructure/cert-manager/config/cluster-issuer.yaml`:

```yaml
---
# Jedyny issuer w klastrze. Secret jabbas-dev-home-ca lezy w namespace
# cert-manager (cluster resource namespace). CA Issuer nie sprawdza
# nameConstraints przy wystawianiu - egzekwuja je klienci.
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: jabbas-dev-home-ca
spec:
  ca:
    secretName: jabbas-dev-home-ca
```

- [ ] **Krok 2: Agregat**

`flux/infrastructure/cert-manager/config/kustomization.yaml`:

```yaml
---
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - jabbas-dev-home-ca.yaml
  - cluster-issuer.yaml
```

- [ ] **Krok 3: Blok w grafie**

Dopisz pod `cert-manager-release` w `flux/cluster/infrastructure.yaml`:

```yaml

# Certificate Traefika zyje tutaj, nie w traefik/: inaczej traefik zalezalby od
# cert-managera, a ten (przez CRD z victoria-metrics) posrednio od traefika -
# zakleszczenie na swiezym bootstrapie. traefik w dependsOn = namespace
# traefik-system juz istnieje.
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: cert-manager-config
  namespace: flux-system
spec:
  interval: 1m0s
  timeout: 5m0s
  wait: true
  prune: true
  sourceRef:
    kind: GitRepository
    name: flux-system
  path: ./flux/infrastructure/cert-manager/config
  dependsOn:
    - name: cert-manager-release
    - name: sealed-secrets
    - name: traefik
```

- [ ] **Krok 4: Walidacja lokalna**

```bash
yamllint .
kustomize build flux/infrastructure/cert-manager/config
uvx flux-local test --enable-helm --path flux/cluster --sources flux-system
```

Oczekiwane: jak w Zadaniu 1 Krok 7; `kustomize build` wypisuje SealedSecret
i ClusterIssuer; `flux-local` zawiera `cert-manager-config`.

- [ ] **Krok 5: Commit, push, PR**

```bash
git add flux/infrastructure/cert-manager/config flux/cluster/infrastructure.yaml
git commit -m "feat(cert-manager): add jabbas-dev-home-ca cluster issuer"
git push origin jarvis/cert-manager-config
gh pr create --title "feat(cert-manager): add jabbas-dev-home-ca cluster issuer" --body-file $TMPDIR/opencode/cert-manager/pr2-body.md
```

**[ZGODA] merge: Grzegorz.**

- [ ] **Krok 6: Weryfikacja**

```bash
kubectl get kustomization cert-manager-config --namespace flux-system --context admin@k8s
kubectl get sealedsecret,secret --namespace cert-manager --context admin@k8s
kubectl get clusterissuer --context admin@k8s
kubectl describe clusterissuer jabbas-dev-home-ca --context admin@k8s
```

Oczekiwane: Kustomization `READY True`; SealedSecret i Secret `jabbas-dev-home-ca`
(typ `kubernetes.io/tls`); ClusterIssuer `READY True`, w `describe` warunek Ready
z komunikatem o zweryfikowanej parze kluczy (`KeyPairVerified` / „Signing CA verified").

**Kryterium sukcesu Etapu 1b:** ClusterIssuer Ready; Traefik nadal bez zmian.

**Rollback 1b:** [ZGODA] revert PR 2. Flux przytnie ClusterIssuer i SealedSecret
(Secret usunie garbage collector). Nic jeszcze nie korzysta z issuera.

---

## Zadanie 4 (PR 3): Certificate obok — Etap 2a

Gałąź: `jarvis/cert-manager-traefik-certificate`.

- [ ] **Krok 1: Certificate**

`flux/infrastructure/cert-manager/config/dev-home-wildcard-certificate.yaml`:

```yaml
---
# Domyslny certyfikat traefik-internal dla wszystkich hostow *.dev.home.
# Ingressy nie maja spec.tls ani adnotacji cert-managera (design D5).
# Odnawiany 30 dni przed koncem; Traefik przeladowuje Secret sam.
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: dev-home-wildcard
  namespace: traefik-system
spec:
  secretName: dev-home-wildcard-tls
  issuerRef:
    group: cert-manager.io
    kind: ClusterIssuer
    name: jabbas-dev-home-ca
  commonName: "*.dev.home"
  dnsNames:
    - "*.dev.home"
  duration: 2160h
  renewBefore: 720h
  privateKey:
    algorithm: ECDSA
    size: 256
    rotationPolicy: Always
```

W `flux/infrastructure/cert-manager/config/kustomization.yaml` dopisz:

```yaml
  - dev-home-wildcard-certificate.yaml
```

- [ ] **Krok 2: Walidacja lokalna, commit, PR** — jak Zadanie 3 Kroki 4–5, commit
  `feat(cert-manager): issue dev-home wildcard certificate`. **[ZGODA] merge: Grzegorz.**

- [ ] **Krok 3: Weryfikacja wystawienia**

```bash
kubectl get certificate,certificaterequest --namespace traefik-system --context admin@k8s
kubectl describe certificate dev-home-wildcard --namespace traefik-system --context admin@k8s
```

Oczekiwane: Certificate `READY True`; `Not After` ≈ dziś + 90 dni; `Renewal Time`
≈ dziś + 60 dni; CertificateRequest `APPROVED True`, `READY True`.

- [ ] **Krok 4: Weryfikacja łańcucha offline [ZGODA — odczyt wartości Secretu]**

```bash
kubectl get secret dev-home-wildcard-tls --namespace traefik-system --output 'jsonpath={.data.tls\.crt}' --context admin@k8s >$TMPDIR/opencode/cert-manager/new-chain.b64
base64 --decode $TMPDIR/opencode/cert-manager/new-chain.b64 >$TMPDIR/opencode/cert-manager/new-chain.pem
grep -c 'BEGIN CERTIFICATE' $TMPDIR/opencode/cert-manager/new-chain.pem
openssl x509 -in $TMPDIR/opencode/cert-manager/new-chain.pem -noout -subject -issuer -dates -ext subjectAltName
```

Kotwica zaufania z repo (publiczna, ta sama, której używają konsumenci):

```bash
yq '.data."ca.crt"' flux/infrastructure/shared-secrets/jabbas-ca.yaml >$TMPDIR/opencode/cert-manager/jabbas-ca.b64
base64 --decode $TMPDIR/opencode/cert-manager/jabbas-ca.b64 >$TMPDIR/opencode/cert-manager/jabbas-ca.crt
openssl verify -CAfile $TMPDIR/opencode/cert-manager/jabbas-ca.crt -untrusted $TMPDIR/opencode/cert-manager/new-chain.pem $TMPDIR/opencode/cert-manager/new-chain.pem
```

Oczekiwane: `2` certyfikaty w `tls.crt` (liść + pośredni; root jest w `ca.crt`, nie
w łańcuchu — jeśli są `3`, też poprawne); liść `issuer=… CN=jabbas-dev-home-ca`,
SAN `DNS:*.dev.home`; `openssl verify` → `OK`.

**Kryterium sukcesu Etapu 2a:** łańcuch weryfikuje się względem tego samego
`jabbas-ca`, którym dziś ufają konsumenci. Metryki `certmanager_certificate_*`
widoczne w VictoriaMetrics (zapytanie jak w Zadaniu 1 Krok 9 z
`query=certmanager_certificate_ready_status`).

**Rollback 2a:** [ZGODA] revert PR 3. Certificate znika, Secret
`dev-home-wildcard-tls` zostaje osierocony (`enableCertificateOwnerRef: false`) —
nieszkodliwy; usunięcie [ZGODA]:
`kubectl delete secret dev-home-wildcard-tls --namespace traefik-system --context admin@k8s`.

---

## Zadanie 5 (PR 4): przełączenie Traefika — Etap 2b

Gałąź: `jarvis/traefik-cert-manager-certificate`.

- [ ] **Krok 1: Zmiana w `flux/infrastructure/traefik/release-internal.yaml`**

```yaml
    tlsStore:
      default:
        defaultCertificate:
          # Wystawiany i odnawiany przez cert-manager:
          # flux/infrastructure/cert-manager/config/dev-home-wildcard-certificate.yaml
          secretName: dev-home-wildcard-tls
```

- [ ] **Krok 2: Walidacja lokalna, commit, PR** — `fix(traefik): serve cert-manager issued dev.home certificate`.
  W opisie PR: rollback = revert tej jednej linii. **[ZGODA] merge: Grzegorz.**

- [ ] **Krok 3: Weryfikacja serwowanego certyfikatu**

```bash
openssl s_client -connect 10.1.200.1:443 -servername authentik.dev.home -CAfile $TMPDIR/opencode/cert-manager/jabbas-ca.crt -verify_return_error -showcerts </dev/null >$TMPDIR/opencode/cert-manager/after.txt 2>&1
grep -E 'depth=|Verify return code' $TMPDIR/opencode/cert-manager/after.txt
openssl x509 -in $TMPDIR/opencode/cert-manager/after.txt -noout -issuer -dates
```

Oczekiwane: `depth=2 … CN = jabbas-ca`, `depth=1 … CN = jabbas-dev-home-ca`,
`depth=0 CN = *.dev.home`, `Verify return code: 0 (ok)`; `notAfter` taki jak w
Zadaniu 4 Krok 3. Powtórz dla `grafana.dev.home` i `tekton.dev.home`.

```bash
kubectl get pods --namespace traefik-system --context admin@k8s
```

Oczekiwane: liczba restartów bez zmian (przeładowanie dynamiczne, bez restartu).

- [ ] **Krok 4: Test konsumentów w Go [ZGODA — Grzegorz]**

  - logowanie do Grafany przez Authentik (Grafana weryfikuje `authentik.dev.home`
    przez `tls_client_ca`);
  - logowanie do Headlampa (OIDC);
  - `kubectl` z kubeconfigiem OIDC (apiserver Talosa weryfikuje issuer
    `authentik.dev.home` przez `certificateAuthority` z `bootstrap/patch/oidc.yaml`);
  - przeglądarka na Macu otwiera `https://grafana.dev.home` bez ostrzeżenia.

```bash
kubectl logs deployment/grafana --namespace grafana --since=15m --context admin@k8s
```

Oczekiwane: brak `x509` w logach. (Nazwę Deploymentu potwierdź
`kubectl get deployments --namespace grafana --context admin@k8s`.)

**Kryterium sukcesu Etapu 2b:** wszystkie powyższe zielone; brak `x509` w logach
Grafany i Headlampa przez 24 h.

**Rollback 2b:** [ZGODA] revert PR 4 — `secretName` wraca na
`dev-home-default-certificate`, który wciąż istnieje; Traefik przełącza w sekundach.
Robić natychmiast przy jakimkolwiek `x509` / `unknown authority` / `name constraint`.

---

## Zadanie 6 (PR 5): sprzątanie i dokumentacja — Etap 2c

Najwcześniej 24 h po Zadaniu 5. Gałąź: `jarvis/traefik-drop-manual-certificate`.

- [ ] **Krok 1: Nikt nie używa starego Secretu**

```bash
grep -rn 'dev-home-default-certificate' flux ../flux-homeapps
kubectl get ingresses --all-namespaces --output 'jsonpath={range .items[*]}{.metadata.namespace}/{.metadata.name} {.spec.tls}{"\n"}{end}' --context admin@k8s
```

Oczekiwane: grep tylko w `traefik/dev-home-default-certificate.yaml` i
`traefik/kustomization.yaml`; żaden Ingress nie ma `spec.tls`.

- [ ] **Krok 2: Usuń** `flux/infrastructure/traefik/dev-home-default-certificate.yaml`
  i jego wpis w `flux/infrastructure/traefik/kustomization.yaml`:

```yaml
---
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - namespace.yaml
  - release-external.yaml
  - release-internal.yaml
```

Tu **nie** stosujemy reguły `prune: false` + `deletionPolicy: Orphan` z AGENTS.md —
ona dotyczy usuwania Kustomization, której obiekty mają przetrwać. Tu usuwamy jeden
obiekt i chcemy, żeby zniknął.

- [ ] **Krok 3: `AGENTS.md`**

W sekcji „Map", w punkcie o `flux/cluster/infrastructure.yaml`, dopisz do zdania
„Gist": `` `sources` → `cert-manager-release` → `cert-manager-config` (also needs `sealed-secrets` + `traefik`). ``

W sekcji „Secrets" dopisz punkt:

```markdown
- TLS: never hand-issue certificates or seal `kubernetes.io/tls` Secrets. `*.dev.home` is served by Traefik's default certificate — `Certificate` `dev-home-wildcard` in `flux/infrastructure/cert-manager/config/`, issued by `ClusterIssuer` `jabbas-dev-home-ca` (intermediate CA under `jabbas-ca`, name-constrained to `dev.home`, valid until 2033-11-24; key sealed in the same directory). Ingresses get no `spec.tls` and no cert-manager annotations (ingress-shim is disabled). Another in-cluster TLS consumer gets its own `Certificate` in its namespace; never reflect private keys. Rotate `jabbas-ca` before 2033-08.
```

- [ ] **Krok 4: Walidacja, commit, PR** — `refactor(traefik): drop hand-issued dev.home certificate`
  (zmiana `AGENTS.md` w tym samym PR). **[ZGODA] merge: Grzegorz.**

- [ ] **Krok 5: Weryfikacja**

```bash
kubectl get sealedsecret,secret --namespace traefik-system --context admin@k8s
```

Oczekiwane: brak `dev-home-default-certificate` (ani SealedSecret, ani Secret);
`dev-home-wildcard-tls` jest. `openssl s_client` jak w Zadaniu 5 Krok 3 — bez zmian.

**Kryterium sukcesu Etapu 2c:** w repo nie ma żadnego ręcznie wystawionego
certyfikatu w zasięgu Fluxa.

**Rollback 2c:** [ZGODA] revert PR 5. SealedSecret wraca z Git (ten sam klucz
sealed-secrets), kontroler odtwarza Secret. Potrzebne tylko, jeśli trzeba wrócić do
Etapu 2b-rollback — wtedy najpierw ten revert, potem revert PR 4. Uwaga: stary
certyfikat ma własne `notAfter` z Zadania 0 Krok 2.

---

## Zadanie 7: Odnowienie w praktyce (opcjonalne, zalecane) [MAC] [ZGODA]

Wymaga `cmctl` (`brew install cmctl`):

```bash
cmctl renew dev-home-wildcard --namespace traefik-system
```

Potem `openssl s_client` jak w Zadaniu 5 Krok 3 — nowy numer seryjny i nowe
`notBefore`, bez restartu podów Traefika. Bez `cmctl`: sprawdzić w dniu
`Renewal Time` z Zadania 4 Krok 3.

---

## Rollback — podsumowanie

Wycofywać w odwrotnej kolejności PR-ów. Każdy revert to merge w tym repo [ZGODA].

| Stan | Jak wrócić | Skutek |
|---|---|---|
| po PR 5 | revert PR 5, potem PR 4 | Traefik na starym SealedSecret |
| po PR 4 | revert PR 4 | natychmiastowe, Traefik przeładowuje |
| po PR 3 | revert PR 3 | osierocony Secret, nieszkodliwy |
| po PR 2 | revert PR 2 | brak issuera |
| po PR 1 | revert PR 1 | `helm uninstall`, CRD zostają |

Zmiana struktury (np. przeniesienie ścieżki albo zmiana nazwy Kustomization
`cert-manager-*`) przy zachowaniu obiektów: najpierw osobny, zreconcilowany commit
z `prune: false` i `deletionPolicy: Orphan`, sprawdzenie
`kubectl get kustomization <nazwa> --namespace flux-system --output 'jsonpath={.spec.prune}{"|"}{.spec.deletionPolicy}' --context admin@k8s`
→ `false|Orphan`, dopiero potem usunięcie bloku (reguła z AGENTS.md).

## Warianty inne niż B

- **A (root w klastrze):** Zadanie 2 skraca się do Kroków 1, 7–9 z `jabbas-ca.crt`
  + kluczem roota zamiast pośredniego; w komentarzu SealedSecretu i w `AGENTS.md`
  opisać brak ograniczeń nazw. Reszta bez zmian.
- **C (nowy root):** osobny plan — redystrybucja zaufania (`bootstrap/patch/oidc.yaml`
  węzeł po węźle przez playbook, `shared-secrets`, `flux-homeapps`, Mac, kontener
  Jarvisa) musi poprzedzić Zadanie 5.

## Przyszli konsumenci

Operator Garage: jego Kustomization dostaje `dependsOn: [cert-manager-release]`;
certyfikaty webhooków wystawia jego własny `Issuer` z chartu — `ClusterIssuer`
`jabbas-dev-home-ca` nie jest do tego potrzebny.
