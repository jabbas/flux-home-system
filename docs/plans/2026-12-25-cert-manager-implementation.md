# cert-manager — plan wdrożenia

> **Dla agentów:** WYMAGANY SUB-SKILL: użyj `superpowers:subagent-driven-development`
> albo `superpowers:executing-plans`. Kroki mają składnię checkboxów (`- [ ]`).

**Cel:** Zastąpić ręcznie wystawiany certyfikat `*.dev.home` (SealedSecret
`dev-home-default-certificate`) certyfikatem wystawianym i odnawianym przez
cert-managera, z alertami przy nieudanym odnowieniu i przed wygaśnięciem urzędu
certyfikacji (CA), bez zmiany zaufania u żadnego konsumenta.

**Architektura:** cert-manager `v1.22.0` z oficjalnego chartu OCI (Open Container
Initiative) jako HelmRelease (`cert-manager-release`); osobna Kustomization
`cert-manager-config` z kluczem pośredniego CA (SealedSecret), `ClusterIssuer` typu
CA, regułą przypomnienia o rotacji CA i `Certificate` Traefika. Pośrednie CA jest
podpisane na Macu kluczem `jabbas-ca` wyeksportowanym z OPNsense (wariant B2)
i ograniczone do `dev.home`. Migracja Traefika w trzech krokach: obok →
przełączenie → sprzątanie.

**Stack:** Flux CD (Kustomization, HelmRelease, HelmRepository OCI), cert-manager,
Sealed Secrets, Traefik, operator VictoriaMetrics (konwersja `ServiceMonitor` /
`PrometheusRule`), OpenSSL 3, Go `crypto/x509`, macOS `security` (ceremonia).

**Design:** `docs/plans/2026-12-25-cert-manager-design.md` (tam uzasadnienia; tu tylko
wykonanie). D3 rozstrzygnięte: **B2**. Pośredni i liść: ECDSA P-384 (polityka
kryptograficzna właściciela).

**Termin:** obecny certyfikat `*.dev.home` (odnowiony ręcznie 2026-12-25 po
wygaśnięciu poprzedniego 2026-12-24) jest ważny do **2027-03-05 20:58:58 GMT**. Cel:
PR 4 scalony najpóźniej **2027-02-15**; jeśli nie — tego dnia decyzja Grzegorza o
kolejnym ręcznym odnowieniu z OPNsense (kontyngencja, design D4).

---

## Oznaczenia i środowisko

- **[ZGODA]** — krok wymaga zgody/akcji Grzegorza: merge PR (pull request) w tym
  repo, mutacja klastra spoza Gita, odczyt wartości Secretu.
- **Host: serwer** — wykonuje Jarvis/implementer na `jarvis.home`, w klonie
  `/var/lib/jarvis/workspace/projects/flux-home-system`.
- **Host: Mac** — wykonuje Grzegorz na swoim Macu. **Zadanie 2 (ceremonia) w całości
  wyłącznie Grzegorz.**

Uwagi:

- Każde polecenie `kubectl` ma `--context admin@k8s`, czasownik na początku.
  **Jedyny wyjątek:** `kubectl create secret … --dry-run=client` w ceremonii — działa
  lokalnie, nie łączy się z klastrem, więc kontekst nie ma znaczenia.
- Na serwerze są `flux`, `helm`, `uvx`, OpenSSL 4.1.1; brakuje `kustomize`, `yq`, `yamllint` i `go`
  (odczyt 2026-12-25 — Zadanie 0 Krok 1 sprawdza ponownie i instaluje).
- Reconcile po merge'u: domyślnie czekać na `interval: 1m` (Flux sam pobiera `main`).
  Ręczny reconcile to mutacja klastra — **[ZGODA]**:
  `flux reconcile kustomization flux-system --namespace flux-system --with-source`.
- Walidacja renderu: `uvx flux-local test --enable-helm --path flux/cluster --sources flux-system`
  (ten sam test co workflow `validate` w CI; potrzebuje `helm` i `kustomize`).
  Jeśli jest `flate`, można też `flate test all --path flux/cluster` — zgodnie z
  `AGENTS.md` jedynym dopuszczalnym niepowodzeniem jest tam `OCIRepository
  homebudget/homebudget` i zablokowany przez niego HelmRelease. Gdy lokalnie nie da
  się uruchomić żadnego, bramką jest workflow `validate` na PR.
- Pliki tymczasowe na serwerze tylko w `$TMPDIR/opencode/cert-manager/`
  (`mkdir -p $TMPDIR/opencode/cert-manager`); pliki tworzy się narzędziem zapisu
  albo przekierowaniem wyjścia prawdziwego narzędzia (`openssl`, `kubectl`, `gh`).
- Dekodowanie base64 zawsze przez `openssl base64 -d -A` (przenośne między Linuksem
  a macOS; dane z `kubectl`/`yq` to jedna linia).
- Każdy PR z gałęzi `jarvis/<temat>` od świeżego `origin/main`
  (`git fetch origin`, `git switch -c jarvis/<temat> origin/main`),
  `git push origin jarvis/<temat>`, `gh pr create`. Opisy PR bez SHA commitów.

## Struktura plików

| Ścieżka | Odpowiedzialność | PR |
|---|---|---|
| `flux/infrastructure/sources/cert-manager.yaml` | HelmRepository OCI `cert-manager` | 1 |
| `flux/infrastructure/sources/kustomization.yaml` | wpis `cert-manager.yaml` | 1 |
| `flux/infrastructure/cert-manager/release/kustomization.yaml` | agregat + komentarz o niejawnej zależności od CRD | 1 |
| `flux/infrastructure/cert-manager/release/namespace.yaml` | ns `cert-manager`, PSA (Pod Security Admission) `restricted` | 1 |
| `flux/infrastructure/cert-manager/release/release.yaml` | HelmRelease `cert-manager` `v1.22.0` | 1 |
| `flux/infrastructure/cert-manager/release/prometheus-rule.yaml` | alerty odnowień | 1 |
| `flux/cluster/infrastructure.yaml` | blok `cert-manager-release` (PR 1), `cert-manager-config` (PR 2) | 1, 2 |
| `flux/infrastructure/cert-manager/config/kustomization.yaml` | agregat | 2, 3 |
| `flux/infrastructure/cert-manager/config/jabbas-dev-home-ca.yaml` | SealedSecret: pośrednie CA (z ceremonii) | 2 |
| `flux/infrastructure/cert-manager/config/cluster-issuer.yaml` | `ClusterIssuer` `jabbas-dev-home-ca` | 2 |
| `flux/infrastructure/cert-manager/config/ca-rotation-rule.yaml` | alert `JabbasCaRotationDue` | 2 |
| `flux/infrastructure/cert-manager/config/dev-home-wildcard-certificate.yaml` | `Certificate` `*.dev.home` | 3 |
| `flux/infrastructure/traefik/release-internal.yaml` | przełączenie `tlsStore` | 4 |
| `flux/infrastructure/traefik/dev-home-default-certificate.yaml` | **usunięty** | 5 |
| `flux/infrastructure/traefik/kustomization.yaml` | usunięty wpis | 5 |
| `AGENTS.md` | graf zależności + reguła TLS + kontrola vmalert po aktualizacji `vm-stack` | 5 |

---

## Zadanie 0: Rozpoznanie (bez zmian)

Wyniki zapisuj do `$TMPDIR/opencode/cert-manager/recon.md` — trafią do opisu PR 1
(Zadanie 1 Krok 8), nie do repo.

- [ ] **Krok 1: Narzędzia i wersja Kubernetes** — Host: serwer

```bash
mkdir -p $TMPDIR/opencode/cert-manager
command -v flux helm kustomize yq yamllint go jq openssl uvx
kubectl version --context admin@k8s
```

Oczekiwane: `Server Version: v1.37.x`; `command -v` wypisuje ścieżkę każdego
dostępnego narzędzia. Brakujące z `kustomize`, `yq`, `yamllint`, `jq` (`jq` jest
użyty w kryteriach vmalert, Zadanie 0 Krok 9, Zadanie 1 Krok 9, Zadanie 3 Krok 8)
instaluje (oficjalne pakiety Arch, bez pytania, ale `pacman -Syu` aktualizuje cały
system — odnotuj w raporcie, który pakiet i po co):

```bash
sudo jarvis-pacman install kustomize go-yq yamllint jq
```

Podaj tylko brakujące nazwy. Alternatywa bez instalacji dla `yamllint`: `uvx yamllint`
(jest `uvx`). `go` tylko wtedy, gdy Grzegorz przekaże test weryfikatora Go na serwer
(Zadanie 2 Krok 10).

Pakiety zainstalowane przez `jarvis-pacman` **nie są w roli Ansible** i znikają przy
przebudowie kontenera. Dla każdego, który będzie potrzebny dalej (co najmniej przez
czas tego wdrożenia), zapisz propozycję
`/var/lib/jarvis/workspace/reports/YYYY-MM-DD-config-package-<nazwa>.md` (dopisanie do
`jarvis_packages` w `jarvis.vars.yaml` repo `jabbas/opencode-jarvis`) i powiadom
Grzegorza.

- [ ] **Krok 2: Obecny certyfikat Traefika — wystawca, ważność, pełny SAN** — Host: serwer

```bash
openssl s_client -connect 10.1.200.1:443 -servername grafana.dev.home -showcerts </dev/null >$TMPDIR/opencode/cert-manager/before.txt 2>&1
openssl x509 -in $TMPDIR/opencode/cert-manager/before.txt -out $TMPDIR/opencode/cert-manager/before-leaf.pem
openssl x509 -in $TMPDIR/opencode/cert-manager/before-leaf.pem -noout -subject -issuer -dates -fingerprint -sha256
openssl x509 -in $TMPDIR/opencode/cert-manager/before-leaf.pem -noout -text
```

Drugie polecenie wydziela pierwszy certyfikat (liść). W `-text` odczytaj sekcję
`X509v3 Subject Alternative Name` (SAN) i `Public Key Algorithm`/`Public-Key`.
**Zapisz do `recon.md`:** wystawcę, `notAfter`, odcisk SHA-256, algorytm i rozmiar
klucza oraz **pełny zbiór SAN**.

Odczyt 2026-12-25 ok. 22:00 UTC, po ręcznym odnowieniu (punkt odniesienia): wystawca
`jabbas-ca`, SAN `DNS:dev.home, DNS:*.dev.home`, RSA 8192, `serial=21` (`openssl`
wypisuje szesnastkowo; dziesiętnie 33), `notBefore=Feb  1 20:58:58 2026 GMT`,
`notAfter=Mar  5 20:58:58 2027 GMT`. Inny serial albo `notAfter` = certyfikat
odnowiony od tamtej pory — zapisz nowe wartości.

Bramki:

- `issuer` ≠ `CN=jabbas-ca` (np. istnieje już jakieś pośrednie) → stop, decyzja Grzegorza.
- `notAfter` < 60 dni od dziś (dla 2027-03-05: od ok. 2027-01-04) → poinformuj
  Grzegorza: Etap 2 ma pierwszeństwo, a stary certyfikat nie posłuży długo jako
  rollback; przypomnij termin decyzji kontyngencji 2027-02-15 (design D4).
- Każda nazwa SAN starego certyfikatu, której **nie pokrywa** `*.dev.home` (wildcard
  pokrywa dokładnie jeden poziom: `grafana.dev.home` tak, apeks `dev.home` i
  `a.b.dev.home` nie), a która leży w `dev.home` → musi być w `dnsNames` w
  Zadaniu 4 (warunek stary ⊆ nowy, design D4). Apeks `dev.home` już tam jest. Nazwa
  spoza `dev.home` → stop, decyzja.

- [ ] **Krok 3: Hosty — jednopoziomowe i pokryte przez SAN** — Host: serwer

```bash
kubectl get ingresses --all-namespaces --output 'jsonpath={range .items[*]}{.spec.ingressClassName} {range .spec.rules[*]}{.host} {end}{"\n"}{end}' --context admin@k8s
kubectl get ingressroutes.traefik.io --all-namespaces --context admin@k8s
grep -rhoE '[a-z0-9.*-]*dev\.home' flux ../flux-homeapps | sort -u
grep -rln 'kind: IngressRoute' flux ../flux-homeapps
```

Źródłem prawdy jest pierwsze polecenie (żywe Ingressy); `grep` po `dev\.home` w obu
repo łapie też nazwy spoza pola `host:` (OIDC, wartości chartów), których
`kubectl` nie pokaże.

Oczekiwane: na `traefik-internal` wyłącznie jednopoziomowe `<nazwa>.dev.home`
(odczyt 2026-12-25: `authentik`, `firecrawl`, `grafana`, `headlamp`, `httpbin`,
`tekton`, `vmui`); hosty publiczne (`*.jabbas.eu`, `jabbas.eu`, `dziegielew.ski`,
`www.dziegielew.ski`) wyłącznie na `traefik-external` (Cloudflare, bez TLS w klastrze);
brak `IngressRoute` (pusty grep, `No resources found` albo brak CRD). Host
wielopoziomowy (`a.b.dev.home`) → wildcard go nie pokrywa: dopisz go do `dnsNames`
w Zadaniu 4 (apeks `dev.home` już tam jest). Lista hostów w design (Kontekst, D4) jest ta sama
— siedem.

- [ ] **Krok 4: Sekrety TLS spoza Git** — Host: serwer

```bash
kubectl get secrets --all-namespaces --field-selector type=kubernetes.io/tls --context admin@k8s
```

Oczekiwane: `traefik-system/dev-home-default-certificate` oraz sekrety webhooków
operatorów (sealed-secrets, metallb, CloudNativePG, VictoriaMetrics, Tekton,
generated-secrets-operator). **Każdy inny wpis** = ręczny sekret nieznany
inwentaryzacji → dopisz go do tabeli w design (osobny commit) przed Etapem 2.

- [ ] **Krok 5: Webhooki w klastrze (inwentaryzacja #8)** — Host: serwer

```bash
kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations --context admin@k8s
```

- [ ] **Krok 6: Właściciel `jabbas-ca` w `grafana`** — Host: serwer

```bash
kubectl describe secret jabbas-ca --namespace grafana --context admin@k8s
```

Odczytaj adnotację `reflector.v1.k8s.emberstack.com/reflects` (`shared-secrets/jabbas-ca`
czy `internal-apps/jabbas-ca`). Znalezisko dla Grzegorza do osobnej poprawki w
`flux-homeapps` — nie blokuje planu.

- [ ] **Krok 7: Serwis i publiczny certyfikat kontrolera sealed-secrets** — Host: serwer

```bash
kubectl get services --namespace kube-system --context admin@k8s
```

```bash
kubectl get --raw '/api/v1/namespaces/kube-system/services/sealed-secrets-controller:8080/proxy/v1/cert.pem' --context admin@k8s >$TMPDIR/opencode/cert-manager/sealed-secrets.pem
openssl x509 -in $TMPDIR/opencode/cert-manager/sealed-secrets.pem -noout -subject -enddate -fingerprint -sha256
openssl x509 -in $TMPDIR/opencode/cert-manager/sealed-secrets.pem -noout -text | grep -E 'Public Key Algorithm|Public-Key|Signature Algorithm' | sort -u
git ls-files | grep -i -E 'sops|\.age$'
git grep -l -i -E 'sops|age1[a-z0-9]{20}' -- . ':!docs' ':!flux/cluster/flux-system/gotk-components.yaml'
```

Oczekiwane: serwis `sealed-secrets-controller` (port `8080`); publiczny certyfikat
sealed-secrets pobrany przez proxy usługi (odczyt, bez mutacji), ważny (odczyt
2026-12-25: do 2035-07-26), klucz `rsaEncryption` 4096 bit, podpis
`sha256WithRSAEncryption`. `git ls-files` pokazuje tylko trzy pliki `.age` bootstrapu
(`bootstrap/provision/00_sealed_secrets-secret.yaml.age`,
`bootstrap/provision/04_flux_secret.yaml.age`,
`bootstrap/patch/provision-secret.yaml.age`), żadnego pliku SOPS; `git grep` jest
pusty. Zapisz odcisk i algorytm do `recon.md` — Grzegorz porówna odcisk w Zadaniu 2
Krok 1. Inna nazwa serwisu → popraw Zadanie 2 Krok 1. Klucz inny niż RSA albo nowy
plik SOPS/age → zapisz w `recon.md` i powiadom Grzegorza (design „Zgodność z polityką
kryptograficzną"); nie blokuje planu, klucz pośredniego i tak idzie do repo wyłącznie
jako SealedSecret.

- [ ] **Krok 8: Weryfikacja chartu `v1.22.0`** — Host: serwer

Jedna ścieżka pliku wartości i renderu: `$TMPDIR/opencode/cert-manager/`.

```bash
mkdir -p $TMPDIR/opencode/cert-manager
helm show chart oci://quay.io/jetstack/charts/cert-manager --version v1.22.0
helm show values oci://quay.io/jetstack/charts/cert-manager --version v1.22.0 >$TMPDIR/opencode/cert-manager/values.yaml
```

Oczekiwane: `version: v1.22.0`, `kubeVersion` obejmuje 1.37 (odczyt 2026-12-25:
`'>= 1.22.0-0'`); zależność `vault-issuer` tylko za warunkiem `externalIssuers.vault`.

Sprawdzenie kluczy użytych w `release.yaml` na pobranym pliku:

```bash
yq '.crds.enabled, .crds.keep, .global.leaderElection.namespace, .replicaCount, .enableCertificateOwnerRef, .extraArgs, .resources, .prometheus.enabled, .prometheus.servicemonitor.enabled, .webhook.replicaCount, .webhook.resources, .cainjector.replicaCount, .cainjector.resources, .startupapicheck.resources' $TMPDIR/opencode/cert-manager/values.yaml
```

Oczekiwane: 14 wartości, **żadna nie jest `null`** (`{}`/`[]`/`false` są w porządku).
`null` = klucz nie istnieje w tej wersji → stop, dostosuj `release.yaml`.

Render z wartościami z planu — sekcję `values:` z Zadania 1 Krok 3 zapisz narzędziem
zapisu do `$TMPDIR/opencode/cert-manager/release-values.yaml` (bez wcięcia `values:`):

```bash
helm template cert-manager oci://quay.io/jetstack/charts/cert-manager --version v1.22.0 --namespace cert-manager --kube-version 1.37.0 --api-versions monitoring.coreos.com/v1 --values $TMPDIR/opencode/cert-manager/release-values.yaml --output-dir $TMPDIR/opencode/cert-manager/render
grep -rh -E 'runAsNonRoot|allowPrivilegeEscalation|type: RuntimeDefault|- ALL|controllers=|leader-election-namespace|resource-policy' $TMPDIR/opencode/cert-manager/render | sort | uniq -c
```

Oczekiwane (sprawdzone 2026-12-25): po `4` wiersze `runAsNonRoot: true`,
`allowPrivilegeEscalation: false`, `type: RuntimeDefault`, `- ALL` (controller,
webhook, cainjector, startupapicheck — profil PSA `restricted`); `1` ×
`--controllers=*,-ingress-shim`; `2` × `--leader-election-namespace=cert-manager`;
`6` × `helm.sh/resource-policy: keep` (po jednym na CRD); w `render/` jest
`servicemonitor.yaml`. Wiersze `runAsNonRoot:` bez wartości pochodzą ze schematów CRD
— pomiń je.

- [ ] **Krok 9: Jak vmalert wybiera reguły** — Host: serwer

```bash
kubectl get vmalert --namespace victoria-metrics --output yaml --context admin@k8s
kubectl get deployment vm-stack-victoria-metrics-operator --namespace victoria-metrics --output 'jsonpath={.spec.template.spec.containers[0].env}' --context admin@k8s
grep -n -E 'selectAllByDefault|ruleSelector|ruleNamespaceSelector' flux/infrastructure/victoria-metrics/release.yaml
```

Oczekiwane (odczyt 2026-12-25): w `spec` `VMAlert` `vm` jest `selectAllByDefault: true`
i **nie ma** `ruleSelector` ani `ruleNamespaceSelector`; w `env` operatora nie ma
`WATCH_NAMESPACE`; `grep` w repo nic nie zwraca (wartość domyślna chartu). Ta
kombinacja wybiera wszystkie `VMRule` w klastrze (design D7) — **żadnych etykiet ani
zmian wartości `vm-stack`**. Inny wynik (selektor zdefiniowany, `selectAllByDefault:
false`, `WATCH_NAMESPACE` ustawione) → stop: dobierz etykiety `PrometheusRule` do
`ruleSelector` albo zaproponuj osobny PR z `ruleNamespaceSelector: {}`, decyzja
Grzegorza. Zapisz wynik do `recon.md`.

Stan bazowy ładowania reguł (do porównania po PR 1):

```bash
kubectl get --raw '/api/v1/namespaces/victoria-metrics/services/vmalert-vm:8080/proxy/api/v1/rules' --context admin@k8s | jq '.data.groups | length'
```

Oczekiwane: liczba grup (odczyt 2026-12-25: `36`).

- [ ] **Krok 10: Algorytmy kluczy i wymiana kluczy (polityka kryptograficzna)** — Host: serwer

Fakty do opisu PR 1, **nie kryteria akceptacji cert-managera** (design „Zgodność z
polityką kryptograficzną"). Wszystko bez odczytu wartości Secretów: łańcuchy z żywych
endpointów.

(a) Algorytmy kluczy w łańcuchach:

```bash
openssl s_client -connect 10.1.200.1:443 -servername grafana.dev.home -showcerts </dev/null 2>&1 | grep -E '^ *[0-9] s:|^ *i:|a:PKEY'
openssl s_client -connect kube.home:6443 -showcerts </dev/null 2>&1 | grep -E '^ *[0-9] s:|^ *i:|a:PKEY'
```

Oczekiwane (odczyt 2026-12-25): Traefik — liść `CN=dev.home`, `PKEY: RSA, 8192 (bit)`,
wystawca `jabbas-ca` (Traefik nie wysyła roota); apiserver — liść
`CN=kube-apiserver` i CA `O=kubernetes`, oba `PKEY: EC, (prime256v1)` (P-256 — dług
w design, nie ten plan). Algorytmy kluczy w samych Secretach `kubernetes.io/tls`
(Krok 4) wymagają odczytu wartości — **[ZGODA]**, tylko jeśli Grzegorz chce pełnej
inwentaryzacji; plan go nie potrzebuje.

(b) Negocjacja hybrydy post-quantum (wymaga OpenSSL ≥ 3.5; serwer ma 4.1.1):

```bash
openssl s_client -connect 10.1.200.1:443 -servername grafana.dev.home -groups X25519MLKEM768 </dev/null 2>&1 | grep -E 'Negotiated TLS1.3 group|Protocol:'
openssl s_client -connect kube.home:6443 -groups X25519MLKEM768 </dev/null 2>&1 | grep -E 'Negotiated TLS1.3 group|Protocol:'
```

Oczekiwane (odczyt 2026-12-25): na obu `Negotiated TLS1.3 group: X25519MLKEM768`,
`Protocol: TLSv1.3`. Wynik wpisz do `recon.md` tak, jak wyszedł — inny wynik niczego
w tym planie nie blokuje (jawny `TLSOption` to dług w design).

(c) `TLSOption` i wersja Traefika:

```bash
kubectl get tlsoptions.traefik.io --all-namespaces --context admin@k8s
git grep -n -i -E 'curvePreferences|tlsOptions' origin/main -- flux
kubectl get helmrelease --all-namespaces --context admin@k8s --output 'jsonpath={range .items[?(@.spec.chart.spec.chart=="traefik")]}{.metadata.namespace}/{.metadata.name} {.spec.chart.spec.version} {.status.history[0].appVersion}{"\n"}{end}'
```

Oczekiwane (odczyt 2026-12-25): `No resources found`; pusty `git grep`; obie instancje
`traefik` i `traefik-internal` na chart 43.2.0, aplikacja v3.8.1. Zlecenie podawało
41.0.2 — to wersja na starszym `main`, na którym oparta jest gałąź planu; źródłem prawdy jest
klaster. Z (b) wynika, że ta wersja Traefika negocjuje hybrydę domyślnie, bez
`TLSOption`; zapisz to jako fakt.

---

## Zadanie 1 (PR 1): cert-manager-release — Host: serwer

Gałąź: `jarvis/cert-manager-release` od `origin/main`.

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
    # deklaruje non-root, seccomp RuntimeDefault, allowPrivilegeEscalation false.
    # Naruszenie profilu = glosny blad instalacji, nie cichy.
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

- [ ] **Krok 3: HelmRelease**

`flux/infrastructure/cert-manager/release/release.yaml`:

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
      # Bez limitu: na swiezym klastrze CRD PrometheusRule i ServiceMonitor
      # (prometheus-operator-crds w victoria-metrics) moga pojawic sie w
      # odstepie; przy limicie 3 HelmRelease moglby utknac. Prawdziwy blad
      # dalej widac jako HelmRelease nie-Ready. Precedens:
      # generated-secrets-operator/release.yaml.
      retries: -1

  upgrade:
    remediation:
      retries: 3

  chart:
    spec:
      chart: cert-manager
      version: "v1.22.0"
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

    # Skasowanie Certificate nie kasuje jego Secretu: przy wycofaniu albo awarii
    # Traefik dalej serwuje certyfikat do konca waznosci.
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

    # Scrapowane przez vmagent: operator VictoriaMetrics konwertuje ServiceMonitor
    # (konwerter wlaczony, vmagent selectAllByDefault). CRD pochodzi z
    # prometheus-operator-crds w Kustomization victoria-metrics - patrz komentarz
    # w kustomization.yaml tego katalogu.
    prometheus:
      enabled: true
      servicemonitor:
        enabled: true
```

- [ ] **Krok 4: Alerty odnowień**

`flux/infrastructure/cert-manager/release/prometheus-rule.yaml`:

```yaml
---
# Nieudane odnowienie nie moze przejsc po cichu. Konwertowane przez operator
# VictoriaMetrics na VMRule; trafia do istniejacego Alertmanagera.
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
          # Etykieta namespace to namespace poda cert-managera; prawdziwy namespace
          # Certificate jest w exported_namespace (scrape z honorLabels: false).
          # Obie reguly Certificate zaleza od honorLabels: false w ServiceMonitor /
          # VMServiceScrape. Zmiana honorLabels albo relabelingu wymaga
          # rownoczesnej zmiany tych regul: bez etykiety exported_namespace
          # "by (exported_namespace, name)" po cichu scali grupy po samym name,
          # a adnotacje wyrenderuja pusty namespace.
          expr: max by (exported_namespace, name) (certmanager_certificate_ready_status{condition="False"}) == 1
          for: 15m
          labels:
            severity: warning
          annotations:
            summary: "Certificate {{ $labels.exported_namespace }}/{{ $labels.name }} nie jest Ready od 15 minut"
            description: "kubectl describe certificate {{ $labels.name }} --namespace {{ $labels.exported_namespace }} --context admin@k8s"
        - alert: CertManagerCertificateExpiringSoon
          # renewBefore to 30 dni, wiec ponizej 14 dni odnowienie zawodzi od ponad
          # 2 tygodni. "> 0": metryka ma wartosc 0, gdy certyfikat nie ma jeszcze
          # notAfter - bez filtra bylby falszywy alarm.
          expr: |
            (
              min by (exported_namespace, name) (certmanager_certificate_expiration_timestamp_seconds > 0)
              - time()
            ) < 14 * 24 * 3600
          for: 1h
          labels:
            severity: critical
          annotations:
            summary: "Certificate {{ $labels.exported_namespace }}/{{ $labels.name }} wygasa za mniej niz 14 dni"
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
grep -rnE '<[A-Za-z_ …-]+>' flux/infrastructure/cert-manager flux/infrastructure/sources/cert-manager.yaml flux/cluster/infrastructure.yaml
```

Oczekiwane: brak wyników (żadnego niewypełnionego placeholdera). Grep tylko po
zmienianych plikach — w całym `flux/` trafiłby w istniejące
`flux/cluster/flux-system/gotk-components.yaml` i `authentik/chart/templates/NOTES.txt`.

```bash
kustomize build flux/infrastructure/cert-manager/release
kustomize build flux/infrastructure/sources
```

Oczekiwane: pierwszy wypisuje Namespace, HelmRelease, PrometheusRule; drugi zawiera
HelmRepository `cert-manager` z `type: oci`.

```bash
kubectl apply --dry-run=client -f flux/infrastructure/cert-manager/release/namespace.yaml --context admin@k8s
```

Oczekiwane: `namespace/cert-manager created (dry run)`.

```bash
uvx flux-local test --enable-helm --path flux/cluster --sources flux-system
```

Oczekiwane: wszystkie testy `PASSED`, wśród nich `cert-manager-release` oraz
HelmRelease `cert-manager`; liczba zebranych elementów większa niż przed zmianą.
Bez lokalnego `helm`/`kustomize` — bramką jest workflow `validate` na PR.

- [ ] **Krok 8: Opis PR, commit, push, PR**

Utwórz narzędziem zapisu `$TMPDIR/opencode/cert-manager/pr1-body.md`:

```markdown
## Co
Instalacja cert-manager v1.22.0 (HelmRelease, CRD przez Helm z keep) + alerty
odnowień. Etap 1a z docs/plans/2026-12-25-cert-manager-implementation.md.
Nic jeszcze nie jest wystawiane; Traefik bez zmian.

## Rozpoznanie (Zadanie 0)
<treść recon.md: certyfikat Traefika (wystawca, notAfter, SHA-256, SAN, algorytm
klucza), hosty, sekrety TLS spoza Git, właściciel jabbas-ca w grafana, weryfikacja
chartu, selekcja reguł vmalert>

## Polityka kryptograficzna — fakty (nie kryteria akceptacji)
<z recon.md, Zadanie 0 Kroki 7 i 10: klucz kontrolera sealed-secrets (algorytm,
rozmiar), pliki .age / brak SOPS, algorytmy łańcuchów Traefika i kube.home:6443,
wynik -groups X25519MLKEM768 na obu, brak TLSOption, wersja Traefika>

Ten PR nie zmienia wymiany kluczy ani algorytmu żadnego certyfikatu.

## Rollback
Revert tego PR: helm uninstall, CRD zostają (keep).

Design: docs/plans/2026-12-25-cert-manager-design.md
```

```bash
git add flux/infrastructure/sources/cert-manager.yaml flux/infrastructure/sources/kustomization.yaml flux/infrastructure/cert-manager/release flux/cluster/infrastructure.yaml
git commit -m "feat(cert-manager): install cert-manager release with alerts"
git push origin jarvis/cert-manager-release
gh pr create --title "feat(cert-manager): install cert-manager release" --body-file $TMPDIR/opencode/cert-manager/pr1-body.md
```

**[ZGODA] merge: Grzegorz** po zielonym `validate`.

- [ ] **Krok 9: Weryfikacja na klastrze (po merge'u i reconcile)**

```bash
kubectl get kustomization cert-manager-release --namespace flux-system --context admin@k8s
kubectl get helmrelease --namespace cert-manager --context admin@k8s
```

Oczekiwane: obie `READY True`.

```bash
kubectl get pods --namespace cert-manager --context admin@k8s
kubectl get events --namespace cert-manager --context admin@k8s
```

Oczekiwane: `cert-manager-…`, `cert-manager-webhook-…`, `cert-manager-cainjector-…`
po jednym, `Running`; Job `startupapicheck` `Completed` albo już usunięty przez
politykę hooka; w zdarzeniach brak `violates PodSecurity`.

```bash
kubectl get crd --context admin@k8s | grep cert-manager.io
```

Oczekiwane: 6 wierszy — 4 w grupie `cert-manager.io` (`certificates`,
`certificaterequests`, `issuers`, `clusterissuers`) i 2 w `acme.cert-manager.io`
(`orders`, `challenges`).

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

Reguły **załadowane przez vmalert**, nie tylko istniejące jako obiekty (design D7):

```bash
kubectl get --raw '/api/v1/namespaces/victoria-metrics/services/vmalert-vm:8080/proxy/api/v1/rules' --context admin@k8s | jq -r '.data.groups[] | select(.name == "cert-manager") | .rules[] | "\(.name) \(.health) \(.lastError)"'
```

Oczekiwane (do kilku minut po pojawieniu się `VMRule`): trzy wiersze —
`CertManagerCertificateNotReady ok`, `CertManagerCertificateExpiringSoon ok`,
`CertManagerMetricsAbsent ok` — z pustym `lastError`. Pusty wynik = vmalert nie
załadował grupy → stop przed PR 2: sprawdź `kubectl describe vmrule cert-manager
--namespace cert-manager --context admin@k8s` i logi operatora, wróć do Zadania 0
Krok 9. Liczba grup (zapytanie z Zadania 0 Krok 9) wzrosła o 1.

```bash
kubectl get --raw '/api/v1/namespaces/victoria-metrics/services/vmselect-ingress:8481/proxy/select/0/prometheus/api/v1/query?query=up%7Bnamespace%3D%22cert-manager%22%7D' --context admin@k8s
```

Oczekiwane (po kilku minutach scrapowania): `"status":"success"` i wynik z wartością
`"1"`. Pusty wynik → diagnozuj `VMServiceScrape` przed przejściem dalej. Metryki
`certmanager_certificate_*` pojawią się dopiero po pierwszym `Certificate` (Zadanie 4).
W nich etykieta `namespace` to zawsze `cert-manager` (namespace scrape'owanego poda),
a namespace `Certificate` jest w `exported_namespace` (scrape z `honorLabels: false`,
design D7) — zapytania i reguły o konkretny `Certificate` filtrują i grupują po
`exported_namespace`. `up{namespace="cert-manager"}` dotyczy samego poda, więc
zostaje przy `namespace`.

**Kryterium sukcesu Etapu 1a:** wszystko powyżej zgodne — w tym grupa
`cert-manager` załadowana przez vmalert z trzema regułami `health ok` — i żadnych
zmian w działaniu Traefika (cert-manager niczego jeszcze nie wystawia).

**Rollback 1a:** [ZGODA] revert PR 1. Flux przytnie HelmRelease → `helm uninstall`;
CRD zostają (`keep`). Nic od nich nie zależy. Pełne usunięcie CRD tylko ręcznie,
[ZGODA]: `kubectl delete crd certificates.cert-manager.io certificaterequests.cert-manager.io issuers.cert-manager.io clusterissuers.cert-manager.io orders.acme.cert-manager.io challenges.acme.cert-manager.io --context admin@k8s`.

**Ponowna instalacja po rollbacku — przypadek do sprawdzenia.** Zostawione CRD
zachowują etykiety i adnotacje własności Helma (`meta.helm.sh/release-name:
cert-manager`, `meta.helm.sh/release-namespace: cert-manager`), więc nowy release
o tej samej nazwie i namespace powinien je przejąć. Jeśli instalacja padnie na
`invalid ownership metadata` — sprawdź te adnotacje
(`kubectl get crd certificates.cert-manager.io --output 'jsonpath={.metadata.annotations}' --context admin@k8s`);
poprawienie ich to mutacja [ZGODA].

---

## Zadanie 2: ceremonia pośredniego CA (B2) — Host: Mac, **wyłącznie Grzegorz** [ZGODA]

Wymaga klucza prywatnego `jabbas-ca` z OPNsense. Wymagany OpenSSL 3.x
(`/usr/bin/openssl` na macOS to LibreSSL — użyj OpenSSL 3 z Homebrew,
`brew install openssl@3`, i upewnij się, że jest pierwszy w `PATH`).
**Wszystkie kroki w jednym oknie terminala** — `WORKDIR` i `INBOX` żyją tylko w tej
sesji. Klon repo na Macu: `~/Projects/flux-home-system` (aktualny `main`).

- [ ] **Krok 0: Narzędzia**

```bash
command -v openssl kubectl kubeseal yq security tmutil go
openssl version
```

Oczekiwane: ścieżka dla każdego z `openssl`, `kubectl`, `kubeseal`, `yq`, `security`,
`tmutil`; `openssl version` → `OpenSSL 3.x` (nie `LibreSSL`). `go` jest opcjonalny:
bez niego Krok 10 idzie ścieżką serwerową (obowiązkowo). Brak któregokolwiek z
pozostałych → zainstaluj (`brew install openssl@3 kubeseal yq`) przed Krokiem 1.
`kubeseal` działa w tej ceremonii wyłącznie offline (`--cert`), więc jego obsługa
`--context` nie ma znaczenia.

- [ ] **Krok 1: Katalog roboczy (lokalny, poza iCloud i Time Machine) i inbox**

```bash
WORKDIR=$(mktemp -d) && cd "$WORKDIR" && umask 077 && echo "$WORKDIR"
tmutil addexclusion "$WORKDIR"
INBOX=/Volumes/<udział-workspace>/inbox
test -d "$INBOX" && echo "inbox OK"
kubectl get --raw '/api/v1/namespaces/kube-system/services/sealed-secrets-controller:8080/proxy/v1/cert.pem' --context admin@k8s > sealed-secrets.pem
openssl x509 -in sealed-secrets.pem -noout -enddate -fingerprint -sha256
```

`mktemp -d` daje katalog pod `/var/folders/…` — lokalny dysk, poza iCloud i poza
workspace Jarvisa (NFS). `INBOX` to `inbox/` workspace Jarvisa zamontowany na Macu
(wpisz rzeczywistą ścieżkę udziału); trafiają tam wyłącznie dane publiczne i
zaszyfrowany SealedSecret. Oczekiwane: `inbox OK`; odcisk certyfikatu sealed-secrets
taki sam jak w `recon.md` z Zadania 0 Krok 7 (Jarvis poda go przed ceremonią). Inny →
STOP (zapieczętowałbyś kluczem, którego kontroler nie zna).

- [ ] **Krok 2: Eksport z OPNsense prosto do `WORKDIR`**

W OPNsense: System → Trust → Authorities → wiersz `jabbas-ca`:

- eksport certyfikatu CA → zapisz jako `$WORKDIR/jabbas-ca.crt`,
- eksport klucza prywatnego CA → zapisz jako `$WORKDIR/jabbas-ca.key`.

W oknie zapisu przeglądarki wskaż wprost `WORKDIR` (ścieżka z `echo` w Kroku 1).
**Nie zapisuj do `~/Downloads` i nie kopiuj klucza przez schowek.**

- [ ] **Krok 3: To jest ten sam `jabbas-ca`, któremu ufa klaster**

```bash
openssl x509 -in jabbas-ca.crt -noout -subject -enddate -fingerprint -sha256
yq -r '.data["ca.crt"]' ~/Projects/flux-home-system/flux/infrastructure/shared-secrets/jabbas-ca.yaml > ca-shared.b64
openssl base64 -d -A -in ca-shared.b64 -out ca-shared.pem
awk '/-----BEGIN CERTIFICATE-----/,/-----END CERTIFICATE-----/' ~/Projects/flux-home-system/bootstrap/patch/oidc.yaml | sed 's/^[[:space:]]*//' > ca-oidc.pem
awk '/-----BEGIN CERTIFICATE-----/,/-----END CERTIFICATE-----/' ~/Projects/flux-home-system/bootstrap/patch/registry-home.yaml | sed 's/^[[:space:]]*//' > ca-registry.pem
for f in jabbas-ca.crt ca-shared.pem ca-oidc.pem ca-registry.pem; do openssl x509 -in "$f" -noout -fingerprint -sha256; done
```

Oczekiwane: `subject=… CN=jabbas-ca`, `notAfter=Nov 25 20:12:17 2033 GMT`, **cztery
identyczne odciski SHA-256**. **Różne → STOP:** OPNsense trzyma inne CA niż to,
któremu ufają apiserver, containerd i konsumenci w klastrze.

- [ ] **Krok 4: Klucz pasuje do certyfikatu roota**

```bash
openssl x509 -in jabbas-ca.crt -noout -pubkey | openssl sha256
openssl pkey -in jabbas-ca.key -pubout | openssl sha256
```

Oczekiwane: dwa identyczne skróty. Różne → STOP (zły plik klucza).

- [ ] **Krok 5: Klucz i CSR pośredniego**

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

CSR (certificate signing request) dotyczy tylko pośredniego. `permitted;DNS:dev.home`
dopuszcza `dev.home` i wszystkie poddomeny; wykluczenie całych przestrzeni IPv4/IPv6
zabrania SAN-ów z adresami IP.

- [ ] **Krok 6: Podpis rootem — ważność do 2033-11-24 — i natychmiastowe skasowanie klucza roota**

Jeśli `openssl x509 -help 2>&1 | grep -c not_after` zwraca ≥ 1 (OpenSSL 3.4+):

```bash
openssl x509 -req -in intermediate.csr -CA jabbas-ca.crt -CAkey jabbas-ca.key -set_serial 0x$(openssl rand -hex 16) -not_after 20331124000000Z -sha512 -extfile intermediate.ext -out intermediate.crt
```

W przeciwnym razie:

```bash
DAYS=$(( ( $(date -j -u -f %Y-%m-%d-%H%M%S 2033-11-24-000000 +%s) - $(date -u +%s) ) / 86400 ))
openssl x509 -req -in intermediate.csr -CA jabbas-ca.crt -CAkey jabbas-ca.key -set_serial 0x$(openssl rand -hex 16) -days "$DAYS" -sha512 -extfile intermediate.ext -out intermediate.crt
```

Od razu potem:

```bash
rm jabbas-ca.key
ls "$WORKDIR"
```

Oczekiwane: `jabbas-ca.key` nie ma na liście. Dalsze kroki używają tylko klucza
pośredniego.

- [ ] **Krok 7: Weryfikacja pośredniego**

```bash
openssl verify -CAfile jabbas-ca.crt intermediate.crt
openssl x509 -in intermediate.crt -noout -enddate -dateopt iso_8601
openssl x509 -in intermediate.crt -noout -text | sed -n '/X509v3 extensions/,/Signature Algorithm/p'
```

Oczekiwane: `intermediate.crt: OK`; `notAfter=2033-11-2…` — **nie później niż
2033-11-24** (przed rootem 2033-11-25); `CA:TRUE, pathlen:0`; `Certificate Sign, CRL
Sign`; w `Name Constraints`: `Permitted: DNS:dev.home` oraz `Excluded:
IP:0.0.0.0/0.0.0.0` i `IP:0:0:0:0:0:0:0:0/0:0:0:0:0:0:0:0`. Brak wpisu IPv6 albo inny
zapis → wektor `IP:fd00::1` w Kroku 8 rozstrzyga, czy wykluczenie działa.
`sed` wypisuje całą sekcję rozszerzeń (do `Signature Algorithm`), bo `Name
Constraints` zajmuje pięć wierszy. Sprawdzone 2026-12-25 na OpenSSL 4.1.1
(serwer, testowy root): ten zapis `nameConstraints` daje dokładnie
`Permitted: DNS:dev.home` i oba wpisy `Excluded: IP:…`.

- [ ] **Krok 8: Wektory negatywne OpenSSL (NAJPIERW)**

Każdy testowy liść ma dozwoloną nazwę `test.dev.home` **plus jedno naruszenie** —
porażka może więc wynikać wyłącznie z ograniczeń nazw. Liście mają rozszerzenia
prawdziwego certyfikatu serwera (`CA:FALSE`, `digitalSignature`, `serverAuth`), żeby
weryfikatory z polityką TLS (Go, Apple `-p ssl`) nie odrzucały ich z innego powodu —
inaczej fałszywy STOP w testach pozytywnych. Klucz testowy jest **ECDSA P-384**, jak
prawdziwy liść (Zadanie 4), więc wektory pozytywne sprawdzają przy okazji, że każdy
weryfikator przyjmuje łańcuch P-384 → P-384 → RSA 4096.

```bash
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-384 -nodes -keyout test.key -subj "/CN=test" -out test.csr
printf '%s\n' 'basicConstraints = critical, CA:FALSE' 'keyUsage = critical, digitalSignature' 'extendedKeyUsage = serverAuth' > leaf-base.ext
for SAN in 'DNS:evil.example.com' 'DNS:x.dev.home.evil.com' 'DNS:*.dev.home.evil.com' 'IP:10.1.200.1' 'IP:fd00::1'; do
  NAME=$(printf '%s' "$SAN" | tr -c 'a-zA-Z0-9' '_')
  { cat leaf-base.ext; printf 'subjectAltName = DNS:test.dev.home, %s\n' "$SAN"; } > "bad-$NAME.ext"
  openssl x509 -req -in test.csr -CA intermediate.crt -CAkey intermediate.key -set_serial 0x$(openssl rand -hex 8) -days 1 -extfile "bad-$NAME.ext" -out "bad-$NAME.crt"
  echo "== $SAN"; openssl verify -CAfile jabbas-ca.crt -untrusted intermediate.crt "bad-$NAME.crt"
done
```

Oczekiwane: dla **każdego** z pięciu — błąd `permitted subtree violation` (trzy
wektory DNS) albo `excluded subtree violation` (oba IP), nigdy `OK`. Którykolwiek
`OK` → STOP, nie seal'uj, powrót do D3. (Ten sam zestaw sprawdzony 2026-12-25 na
OpenSSL 4.1.1 z testowym rootem: dokładnie te komunikaty; powtórzony z kluczem
testowym P-384 — pięć odrzuconych, dwa pozytywne `OK`.)

- [ ] **Krok 9: Wektory pozytywne OpenSSL**

```bash
for SAN in 'DNS:*.dev.home' 'DNS:grafana.dev.home'; do
  NAME=$(printf '%s' "$SAN" | tr -c 'a-zA-Z0-9' '_')
  { cat leaf-base.ext; printf 'subjectAltName = %s\n' "$SAN"; } > "good-$NAME.ext"
  openssl x509 -req -in test.csr -CA intermediate.crt -CAkey intermediate.key -set_serial 0x$(openssl rand -hex 8) -days 1 -extfile "good-$NAME.ext" -out "good-$NAME.crt"
  echo "== $SAN"; openssl verify -CAfile jabbas-ca.crt -untrusted intermediate.crt "good-$NAME.crt"
done
```

Oczekiwane: oba `OK`.

- [ ] **Krok 10: Weryfikator Go `crypto/x509` (apiserver, Grafana, Headlamp) — WYMAGANY**

Wynik Go jest obowiązkowy przed Krokiem 13: to weryfikator apiservera, Grafany i
Headlampa. Jest Go na Macu → wariant A. Nie ma → **wariant B (serwer) jest
obowiązkowy**, nie można go pominąć.

Zapisz `verify.go` w `WORKDIR`:

```go
package main

import (
	"crypto/x509"
	"encoding/pem"
	"fmt"
	"os"
)

func load(path string) *x509.Certificate {
	data, err := os.ReadFile(path)
	if err != nil {
		panic(err)
	}
	block, _ := pem.Decode(data)
	if block == nil {
		panic("no PEM block in " + path)
	}
	certificate, err := x509.ParseCertificate(block.Bytes)
	if err != nil {
		panic(err)
	}
	return certificate
}

// Usage: go run verify.go <root.pem> <intermediate.pem> <leaf.pem> <hostname>
func main() {
	roots := x509.NewCertPool()
	roots.AddCert(load(os.Args[1]))
	intermediates := x509.NewCertPool()
	intermediates.AddCert(load(os.Args[2]))
	_, err := load(os.Args[3]).Verify(x509.VerifyOptions{
		Roots:         roots,
		Intermediates: intermediates,
		DNSName:       os.Args[4],
	})
	if err != nil {
		fmt.Println("FAIL:", err)
		os.Exit(1)
	}
	fmt.Println("OK")
}
```

**Wariant A — Go na Macu** (w `WORKDIR`):

```bash
for f in bad-*.crt; do echo "== $f"; go run verify.go jabbas-ca.crt intermediate.crt "$f" test.dev.home; done
go run verify.go jabbas-ca.crt intermediate.crt good-DNS___dev_home.crt grafana.dev.home
go run verify.go jabbas-ca.crt intermediate.crt good-DNS_grafana_dev_home.crt grafana.dev.home
```

**Wariant B — Go na serwerze** (obowiązkowy, gdy `command -v go` w Kroku 0 nic nie
zwrócił). Na Macu — **wyłącznie certyfikaty i program**, żadnych kluczy:

```bash
mkdir -p "$INBOX/cert-manager-ceremony"
cp jabbas-ca.crt intermediate.crt bad-*.crt good-*.crt verify.go "$INBOX/cert-manager-ceremony/"
ls "$INBOX/cert-manager-ceremony" | grep -c -E '\.key$'
```

Oczekiwane: `0` plików `.key`. Napisz Jarvisowi „uruchom weryfikator Go" i czekaj
w tym samym terminalu (testowe liście są ważne dobę). Jarvis, Host: serwer:

```bash
sudo jarvis-pacman install go
mkdir -p $TMPDIR/opencode/cert-manager/go-verify
cp /var/lib/jarvis/workspace/inbox/cert-manager-ceremony/* $TMPDIR/opencode/cert-manager/go-verify/
```

i w katalogu roboczym `$TMPDIR/opencode/cert-manager/go-verify` te same trzy polecenia
co w wariancie A. Wynik (pełne wyjście) Jarvis zapisuje narzędziem zapisu do
`/var/lib/jarvis/workspace/inbox/cert-manager-ceremony-go.txt`; Grzegorz czyta go
na Macu: `cat "$INBOX/cert-manager-ceremony-go.txt"`.

Oczekiwane (oba warianty): każdy z pięciu `bad-*` → `FAIL: x509: …` z komunikatem
o naruszeniu ograniczeń (np. `not authorized to sign for this name` / `excluded`);
oba `good-*` → `OK`. Go weryfikuje ograniczenia na **wszystkich** SAN-ach liścia, więc
dozwolone `test.dev.home` nie maskuje naruszenia. **Brak wyniku Go (żaden wariant nie
dał siedmiu werdyktów: 5 × `FAIL`, 2 × `OK`) = STOP** — nie przechodź do Kroku 13.

- [ ] **Krok 11: macOS Security framework (Safari, curl na macOS) — WYMAGANY**

```bash
for f in jabbas-ca.crt intermediate.crt bad-*.crt good-*.crt; do openssl x509 -in "$f" -outform der -out "${f%.crt}.der"; done
for f in bad-*.der; do echo "== $f"; security verify-cert -c "$f" -c intermediate.der -r jabbas-ca.der -p ssl -s test.dev.home -L -n; done
security verify-cert -c good-DNS___dev_home.der -c intermediate.der -r jabbas-ca.der -p ssl -s grafana.dev.home -L -n
security verify-cert -c good-DNS_grafana_dev_home.der -c intermediate.der -r jabbas-ca.der -p ssl -s grafana.dev.home -L -n
```

Flagi potwierdź w `man security` (sekcja `verify-cert`): `-c` liść, potem
pośrednie; `-r` kotwica; `-p ssl -s` nazwa hosta; `-L -n` bez sieci i pęku kluczy.
Oczekiwane: siedem werdyktów — pięć `bad-*` → błąd weryfikacji; oba `good-*`
(wildcard i `grafana.dev.home`, oba sprawdzane dla hosta `grafana.dev.home`) →
`…certificate verification successful.` Uwaga: certyfikaty z `-days 1` są ważne
tylko dobę.

- [ ] **Krok 12: Bramka weryfikatorów i zapis wyników ceremonii**

**Bramka przed Krokiem 13** — wszystkie trzy weryfikatory z ceremonii muszą mieć
wynik i każdy musi: odrzucić pięć wektorów negatywnych, przyjąć dwa pozytywne.

| Weryfikator | Krok | Wynik wymagany |
|---|---|---|
| OpenSSL 3 | 8–9 | tak |
| Go `crypto/x509` (Mac albo serwer) | 10 | tak — brak = STOP |
| Apple Security framework | 11 | tak |
| Chrome, Firefox | — | poza ceremonią; jedyne, które mogą być „niesprawdzone" |

**Brak wyniku któregokolwiek z trzech albo przyjęty wektor negatywny → STOP, nie
seal'uj, powrót do D3.**

Zapisz wyniki do `$INBOX/cert-manager-ceremony.txt` — pełna ścieżka na udziale
(ten sam katalog co w Kroku 14, **nie** w `WORKDIR`, który Krok 15 kasuje);
współdzielony workspace, więc **tylko dane publiczne**:

```bash
{ echo "root: $(openssl x509 -in jabbas-ca.crt -noout -fingerprint -sha256)"
  echo "intermediate: $(openssl x509 -in intermediate.crt -noout -fingerprint -sha256)"
  echo "intermediate_not_after: $(openssl x509 -in intermediate.crt -noout -enddate -dateopt iso_8601 | cut -d= -f2)"
  echo "openssl: $(openssl version)"
  echo "go: $(command -v go >/dev/null && go version || echo 'na serwerze, patrz cert-manager-ceremony-go.txt')"
  echo "macos: $(sw_vers -productVersion)"; } > "$INBOX/cert-manager-ceremony.txt"
cat "$INBOX/cert-manager-ceremony.txt"
```

Potem dopisz edytorem do tego pliku wynik dla każdego weryfikatora z tabeli
(np. `OpenSSL: 5/5 odrzucone, 2/2 przyjęte`). `intermediate_not_after` jest już bez
prefiksu `notAfter=` (`cut -d= -f2`) — w formacie `2033-11-24 00:00:00Z`, gotowym do
`date -d` w Zadaniu 3 Krok 3.

- [ ] **Krok 13: Secret i SealedSecret**

```bash
cat intermediate.crt jabbas-ca.crt > ca-chain.crt
kubectl create secret tls jabbas-dev-home-ca --namespace cert-manager --cert=ca-chain.crt --key=intermediate.key --dry-run=client --output yaml > ca-secret.yaml
kubeseal --cert sealed-secrets.pem --format yaml < ca-secret.yaml > sealed.yaml
```

`tls.crt` = pośredni, potem root (kolejność wymagana przez CA Issuer; root dodany,
żeby `ca.crt` wystawianych sekretów wskazywał `jabbas-ca`). Zakres domyślny
`strict` (nazwa + namespace) — celowo nie `cluster-wide`.

Plik docelowy z nagłówkiem — bez powielania `---`, niezależnie od tego, czy
`kubeseal` go wypisał:

```bash
{ printf '%s\n' '---' \
  '# Klucz posredniego CA "jabbas-dev-home-ca" (ECDSA P-384), podpisanego przez' \
  '# jabbas-ca (klucz roota w OPNsense); nameConstraints: tylko dev.home, bez' \
  '# adresow IP; wazny do 2033-11-24. tls.crt = posredni + root. Ceremonia:' \
  '# docs/plans/2026-12-25-cert-manager-implementation.md (Zadanie 2).'; \
  grep -v '^---$' sealed.yaml; } > jabbas-dev-home-ca.yaml
grep -c 'BEGIN' jabbas-dev-home-ca.yaml
grep -c '^---$' jabbas-dev-home-ca.yaml
```

Oczekiwane: `0` (żadnego PEM w jawnej postaci) i `1`.

- [ ] **Krok 14: Przekazanie do Jarvisa**

```bash
cp jabbas-dev-home-ca.yaml "$INBOX/jabbas-dev-home-ca.yaml"
ls "$INBOX"
```

Do `inbox/` trafiają **tylko** zaszyfrowany SealedSecret, plik z Kroku 12 i
(wariant B Kroku 10) certyfikaty testowe z `verify.go` — żadnego klucza. Napisz
Jarvisowi, że ceremonia zakończona.

- [ ] **Krok 15: Sprzątanie**

```bash
cd ~ && rm -rf "$WORKDIR"
pbcopy < /dev/null
fc -W
grep -s -r -c -E "$(printf 'PRIVATE%sKEY|BEGIN%sPRIVATE' ' ' ' ')" ~/.zsh_history ~/.bash_history ~/.zsh_sessions
ls ~/Downloads | grep -i -E 'jabbas|\.key$|\.pem$'
```

`fc -W` zapisuje bieżącą historię zsh do pliku (w bashu zamiast tego `history -w`).
Wzorzec jest składany przez `printf`, więc samo polecenie `grep` (które też trafia do
historii) nie zawiera go dosłownie i nie liczy siebie. Sprawdzane są historia zsh
(`~/.zsh_history` i historie sesji Terminala w `~/.zsh_sessions/`) oraz basha; `-s`
pomija nieistniejące pliki.

Oczekiwane: przy każdym pliku `:0` (polecenia zawierały tylko ścieżki); w
`~/Downloads` nic. Wynik inny niż `0` → usuń te wpisy z pliku historii edytorem. Jeśli eksport jednak trafił do `~/Downloads`: usuń go, a jeśli
w tym czasie zrobiła się kopia Time Machine — w przeglądarce Time Machine na tym
pliku „Usuń wszystkie kopie zapasowe…". Kopia zapasowa klucza pośredniego nie jest
potrzebna (design D3).

---

## Zadanie 3 (PR 2): ClusterIssuer, reguła rotacji, cert-manager-config — Host: serwer

Po merge'u PR 1 i po Zadaniu 2. Jarvis tworzy gałąź `jarvis/cert-manager-config`
od świeżego `origin/main`.

- [ ] **Krok 1: SealedSecret z inbox**

```bash
mkdir -p flux/infrastructure/cert-manager/config
cp /var/lib/jarvis/workspace/inbox/jabbas-dev-home-ca.yaml flux/infrastructure/cert-manager/config/jabbas-dev-home-ca.yaml
grep -c 'BEGIN' flux/infrastructure/cert-manager/config/jabbas-dev-home-ca.yaml
grep -E 'name:|namespace:' flux/infrastructure/cert-manager/config/jabbas-dev-home-ca.yaml
```

Oczekiwane: `0`; nazwa `jabbas-dev-home-ca`, namespace `cert-manager`.

- [ ] **Krok 2: ClusterIssuer**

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

- [ ] **Krok 3: Reguła rotacji CA**

Epoka = `notAfter` pośredniego − 115 dni. Wartość bierzemy z wiersza
`intermediate_not_after:` w `/var/lib/jarvis/workspace/inbox/cert-manager-ceremony.txt`
— bez prefiksu (ani `intermediate_not_after: `, ani `notAfter=`):

```bash
grep '^intermediate_not_after:' /var/lib/jarvis/workspace/inbox/cert-manager-ceremony.txt | cut -d' ' -f2-
```

Oczekiwane: sama data, np. `2033-11-24 00:00:00Z`. Jeśli jednak zaczyna się od
`notAfter=`, odetnij to (`cut -d= -f2`). Potem:

```bash
echo $(( $(date -u -d '<data z poprzedniego polecenia>' +%s) - 115 * 86400 ))
date -u -d @<wynik>
```

Wektor kontrolny (sprawdzony 2026-12-25, GNU date): `date -u -d '2033-11-24 00:00:00Z' +%s`
→ `2016403200`; minus `115 * 86400` = `9936000` daje `2006467200`, a
`date -u -d @2006467200` → `Mon Aug  1 00:00:00 UTC 2033`.

`flux/infrastructure/cert-manager/config/ca-rotation-rule.yaml` (wstaw wyliczoną
epokę w `expr` i datę w komentarzu):

```yaml
---
# Przypomnienie o rotacji jabbas-ca i posredniego jabbas-dev-home-ca.
# cert-manager nie eksportuje metryki waznosci CA, a CA Issuer wystawia liscie,
# ktore przezywaja CA. Epoka = notAfter posredniego - 115 dni (2033-08-01 00:00 UTC
# dla notAfter 2033-11-24); od notAfter - 90 dni nowe liscie (90 dni) przezylyby
# posredni. Przy kazdej rotacji CA podbij epoke. Plan rotacji:
# docs/plans/2026-12-25-cert-manager-design.md (D3, D7).
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: jabbas-ca-rotation
  namespace: cert-manager
spec:
  groups:
    - name: jabbas-ca-rotation
      rules:
        - alert: JabbasCaRotationDue
          expr: vector(time()) > 2006467200
          labels:
            severity: critical
          annotations:
            summary: "Rotacja jabbas-ca i jabbas-dev-home-ca jest wymagana"
            description: "Posredni CA wygasa za mniej niz 115 dni. Wystaw nowy root i posredni; do tego czasu skroc duration Certificate ponizej pozostalego zycia CA."
```

- [ ] **Krok 4: Agregat**

`flux/infrastructure/cert-manager/config/kustomization.yaml`:

```yaml
---
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - jabbas-dev-home-ca.yaml
  - cluster-issuer.yaml
  - ca-rotation-rule.yaml
```

- [ ] **Krok 5: Blok w grafie**

Dopisz pod `cert-manager-release` w `flux/cluster/infrastructure.yaml`:

```yaml

# Certificate Traefika zyje tutaj, nie w traefik/: inaczej traefik zalezalby od
# cert-managera, a ten (przez CRD z victoria-metrics) posrednio od traefika -
# zakleszczenie na swiezym bootstrapie. traefik w dependsOn = namespace
# traefik-system juz istnieje. PrometheusRule w tym katalogu jest bezpieczny
# przechodnio: cert-manager-release nie bedzie Ready bez tych CRD.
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

- [ ] **Krok 6: Walidacja lokalna**

```bash
yamllint .
grep -rnE '<[A-Za-z_ …-]+>' flux/infrastructure/cert-manager flux/cluster/infrastructure.yaml
kustomize build flux/infrastructure/cert-manager/config
uvx flux-local test --enable-helm --path flux/cluster --sources flux-system
```

Oczekiwane: jak w Zadaniu 1 Krok 7; `grep` bez wyników; `kustomize build` wypisuje
SealedSecret, ClusterIssuer i PrometheusRule; `flux-local` zawiera `cert-manager-config`.

- [ ] **Krok 7: Opis PR, commit, push, PR**

`$TMPDIR/opencode/cert-manager/pr2-body.md` (narzędziem zapisu):

```markdown
## Co
Pośrednie CA jabbas-dev-home-ca (SealedSecret), ClusterIssuer, alert rotacji CA.
Etap 1b z docs/plans/2026-12-25-cert-manager-implementation.md. Traefik bez zmian.

## Ceremonia (Zadanie 2, wykonał Grzegorz)
- SHA-256 jabbas-ca: <z /var/lib/jarvis/workspace/inbox/cert-manager-ceremony.txt>
- SHA-256 jabbas-dev-home-ca: <…>
- notAfter pośredniego: <…>; epoka alertu rotacji: <…> (<data UTC>)
- Ograniczenia nazw: OpenSSL <wynik>, Go <wynik, Mac albo serwer>, Apple <wynik>
- vmalert: do weryfikacji po merge (Zadanie 3 Krok 8) — wynik dopisany komentarzem
  do tego PR

## Rollback
Revert tego PR: ClusterIssuer i SealedSecret przycięte; nic jeszcze nie korzysta.

Design: docs/plans/2026-12-25-cert-manager-design.md
```

```bash
git add flux/infrastructure/cert-manager/config flux/cluster/infrastructure.yaml
git commit -m "feat(cert-manager): add jabbas-dev-home-ca cluster issuer"
git push origin jarvis/cert-manager-config
gh pr create --title "feat(cert-manager): add jabbas-dev-home-ca cluster issuer" --body-file $TMPDIR/opencode/cert-manager/pr2-body.md
```

**[ZGODA] merge: Grzegorz.**

- [ ] **Krok 8: Weryfikacja**

```bash
kubectl get kustomization cert-manager-config --namespace flux-system --context admin@k8s
kubectl get sealedsecret,secret --namespace cert-manager --context admin@k8s
kubectl get clusterissuer --context admin@k8s
kubectl describe clusterissuer jabbas-dev-home-ca --context admin@k8s
kubectl get vmrule --namespace cert-manager --context admin@k8s
```

Oczekiwane: Kustomization `READY True`; SealedSecret i Secret `jabbas-dev-home-ca`
(typ `kubernetes.io/tls`); ClusterIssuer `READY True` z komunikatem o zweryfikowanej
parze kluczy (`KeyPairVerified` / „Signing CA verified"); `VMRule` `cert-manager`
i `jabbas-ca-rotation`.

Test reguły rotacji (wektor negatywny i kontrola pozytywna):

```bash
kubectl get --raw '/api/v1/namespaces/victoria-metrics/services/vmselect-ingress:8481/proxy/select/0/prometheus/api/v1/query?query=vector(time())%20%3E%202006467200' --context admin@k8s
kubectl get --raw '/api/v1/namespaces/victoria-metrics/services/vmselect-ingress:8481/proxy/select/0/prometheus/api/v1/query?query=vector(time())%20%3E%201700000000' --context admin@k8s
```

(Użyj epoki z Kroku 3.) Oczekiwane: pierwsze `"result":[]`, drugie — jeden wynik.

Reguła **załadowana przez vmalert** (design D7):

```bash
kubectl get --raw '/api/v1/namespaces/victoria-metrics/services/vmalert-vm:8080/proxy/api/v1/rules' --context admin@k8s | jq -r '.data.groups[] | select(.name == "jabbas-ca-rotation" or .name == "cert-manager") | .name as $group | .rules[] | "\($group) \(.name) \(.health) \(.state) \(.lastError)"'
```

Oczekiwane: cztery wiersze z `health` `ok` i pustym `lastError` — trzy z grupy
`cert-manager` (z PR 1) i `jabbas-ca-rotation JabbasCaRotationDue ok inactive`
(`inactive` = dziś cicha). Brak grupy `jabbas-ca-rotation` → stop, diagnoza jak w
Zadaniu 1 Krok 9; PR 3 nie startuje.

Wynik dopisz do zmergowanego PR 2 (opis miał „do weryfikacji po merge"); treść
zapisz narzędziem zapisu do `$TMPDIR/opencode/cert-manager/pr2-vmalert.md`:

```bash
gh pr comment <numer PR 2> --body-file $TMPDIR/opencode/cert-manager/pr2-vmalert.md
```

**Kryterium sukcesu Etapu 1b:** ClusterIssuer Ready, reguła rotacji załadowana przez
vmalert (`health ok`) i dziś cicha (`inactive`); Traefik nadal bez zmian.

**Rollback 1b:** [ZGODA] revert PR 2. Flux przytnie ClusterIssuer, regułę
i SealedSecret (Secret usunie garbage collector). Nic jeszcze nie korzysta z issuera.

---

## Zadanie 4 (PR 3): Certificate obok — Etap 2a — Host: serwer

Gałąź: `jarvis/cert-manager-traefik-certificate` od `origin/main`.

- [ ] **Krok 1: Certificate**

`flux/infrastructure/cert-manager/config/dev-home-wildcard-certificate.yaml`
(dopisz do `dnsNames` każdą dodatkową nazwę `dev.home` z Zadania 0 Kroki 2–3):

```yaml
---
# Domyslny certyfikat traefik-internal dla wszystkich hostow *.dev.home.
# Ingressy nie maja spec.tls ani adnotacji cert-managera (design D5).
# Odnawiany 30 dni przed koncem; Traefik przeladowuje Secret sam.
# ECDSA P-384 jawnie: polityka kryptograficzna wlasciciela wyklucza nowe
# klucze tylko na 256-bitowym ECC; P-384 jest tez domyslne w 1.22, jawna
# wartosc chroni przed zmiana domyslnych. Jedyne miejsce z algorytmem liscia
# (crypto-agility; design D1 i "Zgodnosc z polityka kryptograficzna").
# Apeks dev.home: jest w SAN starego certyfikatu (warunek stary <= nowy, D4).
# usages jawnie: bez nich lisc nie ma Extended Key Usage (serverAuth), bo
# cert-manager 1.22 nie dodaje go domyslnie (dla ECDSA tylko digital signature).
# Ceremonia weryfikatorow (Go, Apple) testowala liscie z serverAuth.
# key encipherment zbedny: ECDSA nie szyfruje kluczem.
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
    - "dev.home"
  duration: 2160h
  renewBefore: 720h
  usages:
    - digital signature
    - server auth
  privateKey:
    algorithm: ECDSA
    size: 384
    rotationPolicy: Always
```

**Historia wykonania:** PR 3 (#48) wystawił liść **bez** `usages`, czyli bez EKU
`serverAuth` (Krok 4 niżej, ustalenie z 2026-12-25). `usages` dodał osobny PR #49
(**Etap 3b**, `jarvis/cert-manager-usages-and-alert-labels`), scalany **między PR 3
(#48) a PR 4** — razem z poprawką etykiet alertów (Zadanie 1 Krok 4). Zmiana `spec`
`Certificate` sama wymusza ponowne wystawienie (rewizja 2), bez `cmctl renew`;
przy `rotationPolicy: Always` z **nowym kluczem** P-384. Po merge'u #49 powtórz
Kroki 3–4 i sprawdź, że `Revision` wzrosła, a liść ma EKU. Traefik nie jest
dotknięty (dalej serwuje `dev-home-default-certificate`).

W `flux/infrastructure/cert-manager/config/kustomization.yaml` dopisz:

```yaml
  - dev-home-wildcard-certificate.yaml
```

- [ ] **Krok 2: Walidacja, opis PR, commit, PR** — jak Zadanie 3 Kroki 6–7; opis PR
  (`pr3-body.md`): co, SAN starego vs nowego, rollback. Commit
  `feat(cert-manager): issue dev-home wildcard certificate`. **[ZGODA] merge: Grzegorz.**

- [ ] **Krok 3: Weryfikacja wystawienia**

```bash
kubectl get certificate,certificaterequest --namespace traefik-system --context admin@k8s
kubectl describe certificate dev-home-wildcard --namespace traefik-system --context admin@k8s
```

Oczekiwane: Certificate `READY True`; `Not After` ≈ dziś + 90 dni; `Renewal Time`
≈ dziś + 60 dni; CertificateRequest `APPROVED True`, `READY True`. Odrzucenie przez
webhook (ostrzejsza walidacja 1.22) widać jako czerwoną Kustomization
`cert-manager-config` — wtedy popraw spec, Traefik nie jest dotknięty.

`usages` żądania (odczyt bez Secretu; numer `CertificateRequest` = rewizja):

```bash
kubectl get certificaterequest --namespace traefik-system --output 'jsonpath={range .items[*]}{.metadata.name} {.spec.usages}{"\n"}{end}' --context admin@k8s
```

Oczekiwane: przy najnowszym żądaniu `["digital signature","server auth"]`. Puste =
`Certificate` bez `usages` (stan po #48: `dev-home-wildcard-1` puste) → bez Etapu 3b
nie przełączaj.

Metryki `certmanager_certificate_*` dla tego `Certificate` mają `namespace="cert-manager"`
i `exported_namespace="traefik-system"` (Zadanie 1 Krok 9) — filtruj po
`exported_namespace`.

- [ ] **Krok 4: Łańcuch i SAN offline [ZGODA — odczyt wartości Secretu]**

```bash
kubectl get secret dev-home-wildcard-tls --namespace traefik-system --output 'jsonpath={.data.tls\.crt}' --context admin@k8s >$TMPDIR/opencode/cert-manager/new-chain.b64
openssl base64 -d -A -in $TMPDIR/opencode/cert-manager/new-chain.b64 -out $TMPDIR/opencode/cert-manager/new-chain.pem
grep -c 'BEGIN CERTIFICATE' $TMPDIR/opencode/cert-manager/new-chain.pem
openssl x509 -in $TMPDIR/opencode/cert-manager/new-chain.pem -out $TMPDIR/opencode/cert-manager/leaf.pem
openssl x509 -in $TMPDIR/opencode/cert-manager/leaf.pem -noout -subject -issuer -dates -text
openssl x509 -in $TMPDIR/opencode/cert-manager/leaf.pem -noout -ext keyUsage,extendedKeyUsage
yq -r '.data["ca.crt"]' flux/infrastructure/shared-secrets/jabbas-ca.yaml >$TMPDIR/opencode/cert-manager/jabbas-ca.b64
openssl base64 -d -A -in $TMPDIR/opencode/cert-manager/jabbas-ca.b64 -out $TMPDIR/opencode/cert-manager/jabbas-ca.crt
openssl verify -CAfile $TMPDIR/opencode/cert-manager/jabbas-ca.crt -untrusted $TMPDIR/opencode/cert-manager/new-chain.pem $TMPDIR/opencode/cert-manager/leaf.pem
```

Oczekiwane: `2` certyfikaty w `tls.crt` (liść + pośredni; root jest w `ca.crt` —
`3` też poprawne); liść `issuer=… CN=jabbas-dev-home-ca`; w `-text` `Public Key
Algorithm: id-ecPublicKey`, `Public-Key: (384 bit…` (OpenSSL 4.1.1 dopisuje
`field, 192 bit security level`), `ASN1 OID: secp384r1`; SAN
`DNS:*.dev.home, DNS:dev.home`; `-ext keyUsage,extendedKeyUsage` →
`X509v3 Key Usage: critical` / `Digital Signature` **oraz** `X509v3 Extended Key
Usage:` / `TLS Web Server Authentication`. Brak wiersza Extended Key Usage → liść
bez `serverAuth` (stan po #48) → nie przełączaj, najpierw Etap 3b. `openssl verify`
→ `OK` (sam `OK` nie wystarcza: OpenSSL przyjmuje też liść bez EKU);
**warunek stary ⊆ nowy:** każda nazwa SAN starego certyfikatu (Zadanie 0 Krok 2) jest
pokryta przez SAN nowego z `-text` — wprost albo przez `*.dev.home` (jeden poziom).
Choć jedna nazwa starego niepokryta → popraw `dnsNames`, nie przełączaj.

**Kryterium sukcesu Etapu 2a:** łańcuch weryfikuje się względem tego samego
`jabbas-ca`, którym dziś ufają konsumenci; SAN starego ⊆ SAN nowego (z pokryciem
przez wildcard); liść z `Key Usage: Digital Signature` i `Extended Key Usage: TLS
Web Server Authentication`; metryki
`certmanager_certificate_*` widoczne (zapytanie jak w Zadaniu 1 Krok 9 z
`query=certmanager_certificate_ready_status`; wynik z `exported_namespace="traefik-system"`).

**Rollback 2a:** [ZGODA] revert PR 3. Certificate znika, Secret
`dev-home-wildcard-tls` zostaje osierocony (`enableCertificateOwnerRef: false`) —
nieszkodliwy; usunięcie [ZGODA]:
`kubectl delete secret dev-home-wildcard-tls --namespace traefik-system --context admin@k8s`.

---

## Zadanie 5 (PR 4): przełączenie Traefika — Etap 2b — Host: serwer

Gałąź: `jarvis/traefik-cert-manager-certificate` od `origin/main`.

- [ ] **Krok 0: Warunek rollbacku (design D4)** — Host: serwer

Powtórz Zadanie 0 Krok 2 i sprawdź, ile zostało ważności starego certyfikatu
(1209600 s = 14 dni):

```bash
openssl x509 -in $TMPDIR/opencode/cert-manager/before-leaf.pem -noout -serial -enddate -checkend 1209600
```

Oczekiwane (przy celu PR 4 do 2027-02-15): `notAfter=Mar  5 20:58:58 2027 GMT`,
`Certificate will not expire` — rollback 2b (revert PR 4) jest realny do 2027-03-05.
Zapisz `notAfter` w `pr4-body.md`. `Certificate will expire` (zostało < 14 dni) → PR 4
tylko po decyzji Grzegorza z kontyngencji (ręczne odnowienie z OPNsense przed
przełączeniem albo przełączenie z rollbackiem wyłącznie przez ścieżkę awaryjną D4),
wpisanej do `pr4-body.md`.

- [ ] **Krok 1: Zmiana w `flux/infrastructure/traefik/release-internal.yaml`**

```yaml
    tlsStore:
      default:
        defaultCertificate:
          # Wystawiany i odnawiany przez cert-manager:
          # flux/infrastructure/cert-manager/config/dev-home-wildcard-certificate.yaml
          secretName: dev-home-wildcard-tls
```

- [ ] **Krok 2: Walidacja, opis PR, commit, PR** — `fix(traefik): serve cert-manager issued dev.home certificate`.
  W opisie PR (`pr4-body.md`): wynik Kroku 0 i rollback — revert tej jednej linii,
  realny do `notAfter` starego certyfikatu (2027-03-05). **[ZGODA] merge: Grzegorz.**

- [ ] **Krok 3: Weryfikacja serwowanego certyfikatu**

```bash
openssl s_client -connect 10.1.200.1:443 -servername authentik.dev.home -CAfile $TMPDIR/opencode/cert-manager/jabbas-ca.crt -verify_return_error -showcerts </dev/null >$TMPDIR/opencode/cert-manager/after.txt 2>&1
grep -E 'depth=|Verify return code' $TMPDIR/opencode/cert-manager/after.txt
openssl x509 -in $TMPDIR/opencode/cert-manager/after.txt -noout -issuer -dates
grep -E 'a:PKEY|Peer signature type|Negotiated TLS1.3 group' $TMPDIR/opencode/cert-manager/after.txt
openssl x509 -in $TMPDIR/opencode/cert-manager/after.txt -noout -ext keyUsage,extendedKeyUsage
```

Oczekiwane: `depth=2 … CN = jabbas-ca`, `depth=1 … CN = jabbas-dev-home-ca`,
`depth=0 CN = *.dev.home`, `Verify return code: 0 (ok)`; `notAfter` jak w Zadaniu 4
Krok 3; liść i pośredni `a:PKEY: EC, (secp384r1)`, `Peer signature type:
ecdsa_secp384r1_sha384` — OpenSSL przyjmuje P-384; serwowany liść ma `Digital
Signature` i `Extended Key Usage: TLS Web Server Authentication` (ten sam liść co w
Zadaniu 4 Krok 4 po Etapie 3b; brak EKU → Traefik serwuje liść sprzed #49 albo inny
Secret → rollback 2b i diagnoza). Grupę wymiany kluczy zapisz jako
fakt (porównanie z Zadaniem 0 Krok 10; nie jest kryterium). Powtórz dla
`grafana.dev.home`, `tekton.dev.home` i apeksu: `-servername dev.home` (sprawdza tylko
łańcuch i SAN; apeks nie ma Ingressa).

```bash
kubectl get pods --namespace traefik-system --context admin@k8s
```

Oczekiwane: liczba restartów bez zmian (przeładowanie dynamiczne).

- [ ] **Krok 4: Konsumenci [ZGODA — Grzegorz]**

  - logowanie do Grafany przez Authentik (Go; weryfikuje `authentik.dev.home` przez `tls_client_ca`);
  - logowanie do Headlampa (OIDC, Go);
  - `kubectl` z kubeconfigiem OIDC (apiserver Talosa, Go, `certificateAuthority`
    z `bootstrap/patch/oidc.yaml`);
  - Safari i Chrome na Macu otwierają `https://grafana.dev.home` bez ostrzeżenia.

Każdy z tych klientów jest zarazem testem obsługi ECDSA P-384 (Go — apiserver,
Grafana, Headlamp; Apple — Safari; Chrome). Błąd typu `unsupported elliptic curve` /
`bad signature` → rollback 2b i zapis klienta (design, ryzyko „Klient nie obsługuje
ECDSA P-384").

```bash
kubectl get deployments --namespace grafana --context admin@k8s
kubectl logs deployment/<nazwa z poprzedniego polecenia> --namespace grafana --since=15m --context admin@k8s
```

Oczekiwane: brak `x509` w logach (to samo dla Headlampa w `internal-apps`).

**Kryterium sukcesu Etapu 2b:** wszystkie powyższe zielone; brak `x509` w logach
Grafany i Headlampa przez 24 h.

**Rollback 2b:** [ZGODA] revert PR 4 — `secretName` wraca na
`dev-home-default-certificate`, który wciąż istnieje; Traefik przełącza w sekundach.
Robić natychmiast przy jakimkolwiek `x509` / `unknown authority` / `name constraint`
— do `notAfter` starego certyfikatu (2027-03-05). Po tej dacie revert wraca na
certyfikat wygasły: wtedy ścieżka awaryjna z design D4.

---

## Zadanie 6: wymuszone odnowienie — bramka przed PR 5 — Host: Mac [ZGODA]

Wymaga `cmctl` — preferowana instalacja `brew install cmctl`; to mutacja klastra.

Przed odnowieniem (Host: serwer) zapisz numer seryjny serwowanego certyfikatu z
`after.txt` (Zadanie 5 Krok 3):

```bash
openssl x509 -in $TMPDIR/opencode/cert-manager/after.txt -noout -serial -startdate
```

Odnowienie i czekanie na nową rewizję (Host: Mac, jeden terminal):

```bash
BEFORE=$(kubectl get certificate dev-home-wildcard --namespace traefik-system --output 'jsonpath={.status.revision}' --context admin@k8s); echo "revision przed: $BEFORE"
cmctl renew dev-home-wildcard --namespace traefik-system --context admin@k8s
for i in $(seq 1 30); do AFTER=$(kubectl get certificate dev-home-wildcard --namespace traefik-system --output 'jsonpath={.status.revision}' --context admin@k8s); [ "$AFTER" -gt "$BEFORE" ] && break; sleep 10; done; echo "revision po: $AFTER"
if [ "$AFTER" -gt "$BEFORE" ]; then kubectl wait certificate/dev-home-wildcard --namespace traefik-system --for=condition=Ready --timeout=5m --context admin@k8s; else echo "BLAD: revision bez zmian po 5 minutach - stop"; false; fi
```

Oczekiwane: `revision po` = `revision przed` + 1 (najwyżej po 5 minutach), potem
`condition met`. Ostatnia linia uruchamia `kubectl wait` **tylko** przy nowej
rewizji; w przeciwnym razie wypisuje `BLAD: …` i kończy się kodem błędu. `BLAD` albo
`timed out` z `kubectl wait` → stop, `kubectl describe certificate dev-home-wildcard --namespace traefik-system
--context admin@k8s`; dalszych kroków nie wykonuj.

Potem (Host: serwer) `openssl s_client` jak w Zadaniu 5 Krok 3 (nadpisuje
`after.txt`) i:

```bash
openssl x509 -in $TMPDIR/opencode/cert-manager/after.txt -noout -serial -startdate
kubectl get pods --namespace traefik-system --context admin@k8s
```

Oczekiwane: numer seryjny **inny** niż zapisany przed odnowieniem i nowsze
`notBefore`; restarty podów Traefika bez zmian (przeładowanie dynamiczne). Stary
serial → Traefik nie podjął nowego Secretu: odczekaj minutę i powtórz; dalej stary →
stop, diagnoza.

`cmctl renew` jest **jedyną** drogą przez tę bramkę (design D4, „Bramka
sprzątania"); czekanie na automatyczne odnowienie po `Renewal Time` nie zastępuje
tego zadania. Bez `cmctl` Zadanie 7 nie startuje.

---

## Zadanie 7 (PR 5): sprzątanie i dokumentacja — Etap 2c — Host: serwer

- [ ] **Krok 1: Bramka sprzątania** — wszystkie trzy muszą być spełnione:

  1. `notAfter` starego certyfikatu (Zadanie 0 Krok 2) wpisany do opisu PR 5,
     z wnioskiem: jak długo revert PR 5 jest jeszcze realnym rollbackiem;
  2. Zadanie 6 (`cmctl renew`) zakończone sukcesem — bez wyjątku na czekanie na
     automatyczne odnowienie (design D4);
  3. minęły ≥ 24 h od Zadania 5 bez `x509` u konsumentów.

  Jeśli stary certyfikat (dziś: do 2027-03-05) wygasa w ciągu 14 dni albo już
  wygasł — opis PR mówi wprost, że rollbackiem nie jest już revert, tylko ścieżka
  awaryjna z design D4.

- [ ] **Krok 2: Nikt nie używa starego Secretu**

```bash
grep -rn 'dev-home-default-certificate' flux ../flux-homeapps
kubectl get ingresses --all-namespaces --output 'jsonpath={range .items[*]}{.metadata.namespace}/{.metadata.name} {.spec.tls}{"\n"}{end}' --context admin@k8s
```

Oczekiwane: grep tylko w `traefik/dev-home-default-certificate.yaml` i
`traefik/kustomization.yaml`; żaden Ingress nie ma `spec.tls`.

- [ ] **Krok 3: Usuń** `flux/infrastructure/traefik/dev-home-default-certificate.yaml`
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

- [ ] **Krok 4: `AGENTS.md`**

W sekcji „Map", w punkcie o `flux/cluster/infrastructure.yaml`, dopisz do zdania
„Gist": `` `sources` → `cert-manager-release` → `cert-manager-config` (also needs `sealed-secrets` + `traefik`). ``

W sekcji „Secrets" dopisz dwa punkty:

```markdown
- TLS: never hand-issue certificates or seal `kubernetes.io/tls` Secrets. `*.dev.home` is served by Traefik's default certificate — `Certificate` `dev-home-wildcard` in `flux/infrastructure/cert-manager/config/`, issued by `ClusterIssuer` `jabbas-dev-home-ca` (ECDSA P-384 intermediate CA under `jabbas-ca`, whose key lives in OPNsense; name-constrained to `dev.home`, valid until 2033-11-24; key sealed in the same directory). New certificates use `privateKey: {algorithm: ECDSA, size: 384, rotationPolicy: Always}` — never P-256 (crypto policy); the algorithm is set only in the `Certificate`. Ingresses get no `spec.tls` and no cert-manager annotations (ingress-shim is disabled). Another in-cluster TLS consumer gets its own `Certificate` in its namespace; never reflect private keys. Alert `JabbasCaRotationDue` fires on 2033-08-01: rotate `jabbas-ca` and the intermediate then.
- After every `vm-stack` upgrade, check that vmalert still loads the groups `cert-manager` and `jabbas-ca-rotation` with `health` `ok`: `kubectl get --raw '/api/v1/namespaces/victoria-metrics/services/vmalert-vm:8080/proxy/api/v1/rules' --context admin@k8s | jq -r '.data.groups[] | select(.name == "cert-manager" or .name == "jabbas-ca-rotation") | .name as $group | .rules[] | "\($group) \(.name) \(.health)"'`. Rule selection relies on the chart default `selectAllByDefault: true`; a missing group means certificate alerts are silently gone.
```

- [ ] **Krok 5: Walidacja, opis PR (`pr5-body.md` z bramką z Kroku 1), commit, PR** —
  `refactor(traefik): drop hand-issued dev.home certificate` (z `AGENTS.md` w tym
  samym PR). **[ZGODA] merge: Grzegorz.**

- [ ] **Krok 6: Weryfikacja**

```bash
kubectl get sealedsecret,secret --namespace traefik-system --context admin@k8s
```

Oczekiwane: brak `dev-home-default-certificate` (ani SealedSecret, ani Secret);
`dev-home-wildcard-tls` jest. `openssl s_client` jak w Zadaniu 5 Krok 3 — bez zmian.

**Kryterium sukcesu Etapu 2c:** w repo nie ma żadnego ręcznie wystawionego
certyfikatu w zasięgu Fluxa.

**Rollback 2c:** [ZGODA] revert PR 5 — SealedSecret wraca z Git (ten sam klucz
sealed-secrets), kontroler odtwarza Secret. **Realny tylko do `notAfter` starego
certyfikatu.** Po tej dacie: ścieżka awaryjna z design D4 (Secret
`dev-home-wildcard-tls` żyje do swojego `notAfter`; w ostateczności ręczny liść).

---

## Rollback — podsumowanie

Wycofywać **w odwrotnej kolejności PR-ów**, każdy revert to merge w tym repo [ZGODA].
Revert PR N wymaga wcześniejszego revertu wszystkich PR > N, które są już na `main`.

„Po PR N" = co najmniej PR N jest scalony; żeby cofnąć PR N, najpierw cofnij każdy
wyższy już scalony PR (kolumna „Jak wrócić").

| Stan | Jak wrócić | Skutek |
|---|---|---|
| po PR 5 | revert PR 5, potem PR 4 | Traefik na starym SealedSecret — tylko do jego `notAfter` (2027-03-05); potem ścieżka awaryjna (D4) |
| po PR 4 | (najpierw PR 5, jeśli scalony) revert PR 4 | natychmiastowe, Traefik przeładowuje — do 2027-03-05; potem ścieżka awaryjna (D4) |
| po PR 3 | (najpierw PR 5, potem PR 4, jeśli scalone) revert PR 3 | osierocony Secret, nieszkodliwy |
| po PR 2 | (najpierw PR 5, PR 4, PR 3, jeśli scalone) revert PR 2 | brak issuera |
| po PR 1 | (najpierw PR 5, PR 4, PR 3, PR 2, jeśli scalone) revert PR 1 | `helm uninstall`, CRD zostają; ponowna instalacja — przypadek do sprawdzenia (Zadanie 1, Rollback 1a) |

Zmiana struktury (np. przeniesienie ścieżki albo zmiana nazwy Kustomization
`cert-manager-*`) przy zachowaniu obiektów: najpierw osobny, zreconcilowany commit
z `prune: false` i `deletionPolicy: Orphan`, sprawdzenie
`kubectl get kustomization <nazwa> --namespace flux-system --output 'jsonpath={.spec.prune}{"|"}{.spec.deletionPolicy}' --context admin@k8s`
→ `false|Orphan`, dopiero potem usunięcie bloku (reguła z AGENTS.md).

## Przyszli konsumenci

Operator Garage: jego Kustomization dostaje `dependsOn: [cert-manager-release]`;
certyfikaty webhooków wystawia jego własny `Issuer` z chartu — `ClusterIssuer`
`jabbas-dev-home-ca` nie jest do tego potrzebny.
