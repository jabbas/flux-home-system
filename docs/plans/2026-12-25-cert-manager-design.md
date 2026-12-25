# cert-manager w klastrze — design

Data: 2026-12-25
Status: zatwierdzony do planu wdrożenia. D3 rozstrzygnięte 2026-12-25 przez Grzegorza
(wariant B2). Trzy rundy przeglądu `@reviewer` uwzględnione; dostosowany do polityki
kryptograficznej właściciela (2026-12-25).

## Cel

Cel podany przez właściciela: **używać cert-managera zamiast ręcznie dodawanych
rzeczy** — ręcznie wystawianych i doklejanych certyfikatów oraz sekretów TLS
(Transport Layer Security), takich jak SealedSecret `dev-home-default-certificate`.

W praktyce oznacza to trzy wymagania, z których wynika każdy element tego projektu:

- **W1 — żadnego ręcznie wystawionego certyfikatu serwera w Git.** Certyfikat
  powstaje z deklaracji `Certificate` w repo, a nie z `openssl` na Macu i `kubeseal`.
- **W2 — automatyczne odnawianie**, bez kalendarza w głowie właściciela.
- **W3 — nieudane odnowienie i zbliżające się wygaśnięcie urzędu certyfikacji nie
  przechodzą po cichu** (zasada #10): alert przychodzi na długo przed problemem.

Poza celem (żeby nie rozdmuchać zakresu): zmiana zaufania urządzeń i węzłów,
certyfikaty poza klastrem (`registry.home`, Proxmox, OPNsense), infrastruktura
kluczy (PKI, public key infrastructure) samego Talosa.

## Kontekst — stan faktyczny

- Talos, 3 węzły control-plane (`talos1-3`), Kubernetes 1.37, wszystko wdraża Flux
  z `main`. cert-managera nie ma (brak definicji zasobu, CRD — Custom Resource
  Definition — `certificates.cert-manager.io`).
- Traefik `traefik-internal` (`flux/infrastructure/traefik/release-internal.yaml`)
  ma `tlsStore.default.defaultCertificate.secretName: dev-home-default-certificate`.
  Ten Secret to SealedSecret (`cluster-wide`, typ `kubernetes.io/tls`) w
  `flux/infrastructure/traefik/dev-home-default-certificate.yaml`, wystawiony ręcznie
  przez prywatny urząd certyfikacji (CA, certificate authority) `jabbas-ca`.
- **Żaden Ingress w obu repozytoriach nie ma `spec.tls`, nie ma też żadnego
  `IngressRoute`.** Hosty `*.dev.home` (żywe Ingressy na `traefik-internal`, odczyt
  2026-12-25, zgodne z repo): `authentik`, `firecrawl`, `grafana`, `headlamp`,
  `httpbin` (`flux-homeapps/demos/httpbin.yaml`), `tekton`, `vmui` — siedem, wszystkie
  jednopoziomowe; wszystkie dostają certyfikat domyślny Traefika. Publiczne `*.jabbas.eu` idą przez Cloudflare (TLS
  kończy się na krawędzi Cloudflare, tunel `cloudflared` dostarcza HTTP do
  `traefik-external`, który nie ma TLS w ogóle).
- **Incydent 2026-12-24 (motywacja):** certyfikat Traefika `*.dev.home` z serialem
  25 (`0x19`; serial według komunikatu commita odnowienia) wygasł **2026-12-24
  21:34:21 GMT** bez żadnego alertu (`notAfter` z odczytu `openssl s_client` na
  `10.1.200.1:443` 2026-12-25 ok. 21:54 UTC). Przez ok. dobę
  każdy klient weryfikujący `*.dev.home` (OIDC apiservera, Grafana przez Authentik,
  Headlamp, przeglądarki) dostawał błąd wygaśnięcia. Dokładnie to wykluczają W2 i W3.
- **Ręczne odnowienie 2026-12-25 ok. 21:59 UTC:** Grzegorz podmienił `tls.crt` w
  SealedSecrecie `dev-home-default-certificate` na certyfikat wystawiony przez
  OPNsense (commit `fix(traefik): renew dev.home default certificate`); `tls.key`
  bez zmian. **Obecny certyfikat** (odczyt `openssl s_client` 2026-12-25 ok. 22:00
  UTC na `10.1.200.0:443` i `10.1.200.1:443` — obie instancje serwują ten sam):
  `CN=dev.home`, SAN `DNS:dev.home, DNS:*.dev.home`, serial 33 (`openssl` wypisuje
  szesnastkowo `serial=21`), RSA 8192, podpis `sha256WithRSAEncryption`, wystawca
  `jabbas-ca`, „OPNsense Generated Server Certificate", `notBefore` 2026-02-01,
  `notAfter` **2027-03-05 20:58:58 GMT**. Skutki dla planu: (1) **2027-03-05 to
  twardy termin projektu** — przełączenie i okno rollbacku muszą się zmieścić przed
  nim (D4); (2) SAN zawiera apeks `dev.home`, więc nowy `Certificate` ma
  `dnsNames: ["*.dev.home", "dev.home"]` (warunek pokrycia SAN, D4); (3) klucz liścia
  nie został wymieniony przy odnowieniu (ryzyka).
- `jabbas-ca`: klucz RSA 4096, podpis SHA-512, `CN=jabbas-ca, O=Jabbas, L=Cracow,
  ST=Malopolska, C=PL`, ważny 2023-11-26 → **2033-11-25 20:12:17 GMT**.
- **Klucz prywatny `jabbas-ca` jest w OPNsense** (System → Trust → Authorities) —
  stamtąd da się go wyeksportować. Publiczny certyfikat (format PEM, Privacy-Enhanced
  Mail) jest też w repozytorium `container-registry`
  (`roles/prepare-os/files/jabbas-ca.crt`), w `opencode-jarvis` (kotwica zaufania
  w kontenerze Jarvisa) i w kilku miejscach tego repo (inwentaryzacja niżej).
- Sealed Secrets: klucz przywracany przy bootstrapie z
  `bootstrap/provision/00_sealed_secrets-secret.yaml.age`, nigdy nie regenerowany.
  Kontroler: HelmRelease `sealed-secrets-controller` w `kube-system`; jego publiczny
  certyfikat to RSA 4096 (odczyt 2026-12-25). Ten plik `.age` (oraz
  `bootstrap/provision/04_flux_secret.yaml.age` i `bootstrap/patch/provision-secret.yaml.age`)
  jest zaszyfrowany age do odbiorcy `ssh-ed25519` — patrz „Zgodność z polityką
  kryptograficzną".
- Reflector replikuje sekrety między namespace'ami (`shared-secrets/jabbas-ca.yaml`
  → `grafana`, `ci`, `homebudget`).
- Metryki: operator VictoriaMetrics z konwerterem Prometheus włączonym
  (`disable_prometheus_converter: false`); CRD `ServiceMonitor`/`PrometheusRule`
  pochodzą z HelmRelease `prometheus-operator-crds` w Kustomization
  `victoria-metrics`. Precedens podłączenia nowego komponentu:
  `generated-secrets-operator/release.yaml`.
- DNS (Domain Name System): właściciel nie chce split-horizon DNS; `.home` nie jest
  domeną publiczną.
- Operator Garage (`docs/research/garage-operator-analysis.md`) wymaga cert-managera
  dla swoich webhooków — przyszły konsument, nie cel tego wdrożenia.

## Inwentaryzacja ręcznie zarządzanego materiału TLS/CA

Przeszukane: `flux-home-system` (całe), `flux-homeapps` (lokalny klon),
`opencode-jarvis`. Obecny certyfikat Traefika odczytany 2026-12-25 (przed i po ręcznym odnowieniu,
wyżej).
Pozostały stan żywego klastra (sekrety `kubernetes.io/tls` spoza Git, certyfikaty
webhooków) **nie jest zweryfikowany** — potwierdza go Zadanie 0 planu.

| # | Co | Gdzie | Rodzaj | Rozstrzygnięcie |
|---|---|---|---|---|
| 1 | Certyfikat `*.dev.home` (liść + klucz) | `flux/infrastructure/traefik/dev-home-default-certificate.yaml` | SealedSecret `kubernetes.io/tls`, ręcznie wystawiony | **ZASTĄPIĆ** `Certificate` `dev-home-wildcard` (Etap 2) |
| 2 | Publiczny certyfikat `jabbas-ca` | `flux/infrastructure/shared-secrets/jabbas-ca.yaml` (Secret `ca.crt`, reflector → `grafana`, `ci`, `homebudget`) | kotwica zaufania | **ZOSTAWIĆ.** Publiczny, statyczny (do 2033) punkt zaufania, a nie certyfikat do wystawiania. cert-manager nie dystrybuuje zaufania; jego dokumentacja wprost odradza używanie `ca.crt` z wystawionych sekretów jako magazynu zaufania. Patrz D6 |
| 3 | Druga kopia `jabbas-ca` | `flux-homeapps/internal-apps/jabbas-ca.yaml` (dla Headlampa, reflector → `grafana`) | kotwica zaufania, duplikat | **ZOSTAWIĆ treść, usunąć duplikat — osobna zmiana w `flux-homeapps`, poza tym projektem.** Dwa źródła o tej samej nazwie mają auto-refleksję do `grafana` — łamie zasadę „jeden właściciel na obiekt". Która kopia wygrywa — niezweryfikowane, Zadanie 0 |
| 4 | PEM `jabbas-ca` dla OIDC (OpenID Connect) apiservera | `bootstrap/patch/oidc.yaml` (`KubeAuthenticationConfig`) | kotwica zaufania w konfiguracji maszyn Talosa | **POZA ZAKRESEM / ZOSTAWIĆ.** Talos konsumuje to przed istnieniem klastra i Fluxa; cert-manager nie zasila konfiguracji maszyn. Przy wariancie B2 nic się tu nie zmienia |
| 5 | PEM `jabbas-ca` dla containerd | `bootstrap/patch/registry-home.yaml` (`RegistryTLSConfig`) | kotwica zaufania | **POZA ZAKRESEM / ZOSTAWIĆ** — jak #4 |
| 6 | Certyfikat serwera `registry.home` | repo `container-registry`, kontener LXC (Linux Containers) 1002 | ręcznie wystawiony, poza klastrem | **POZA ZAKRESEM.** Host poza klastrem; cert-manager musiałby dostarczać sekret do kontenera (nowy mechanizm synchronizacji). Celowo wykluczony też ograniczeniem nazw pośredniego CA (dozwolone tylko `dev.home`) |
| 7 | Konsumenci CA: Grafana (`extraSecretMounts`, `tls_client_ca`), Headlamp (`-oidc-ca-file`), `OCIRepository` homebudget (`certSecretRef`), BuildKit w `ci` | `grafana/release.yaml`, `tekton/ci/buildkit.yaml`, `flux-homeapps` | konsumenci kotwicy | **ZOSTAWIĆ** — łańcuch kończy się na tym samym `jabbas-ca` |
| 8 | Certyfikaty webhooków operatorów (sealed-secrets, metallb, CloudNativePG, VictoriaMetrics, Tekton, generated-secrets-operator) | generowane przez same charty/operatory | automatyczne, nie ręczne | **ZOSTAWIĆ.** Nie są ręczne; przepięcie ich na cert-managera uzależniłoby rdzeń infrastruktury od cert-managera w grafie bootstrapu bez żadnego zysku |
| 9 | PKI Talosa / Kubernetes (`bootstrap/secrets.yaml`, certyfikat `kube.home`, etcd) | Talos | zarządzane przez Talos | **POZA ZAKRESEM** — własna rotacja Talosa |
| 10 | Kotwica w kontenerze Jarvisa / na Macu | `opencode-jarvis/roles/prepare-os/files/jabbas-ca.crt`, pęk kluczy macOS | kotwica zaufania | **POZA ZAKRESEM** — przy B2 bez zmian |
| 11 | Klucz prywatny `jabbas-ca` | OPNsense (System → Trust → Authorities) | klucz roota | **ZOSTAWIĆ w OPNsense.** Używany raz, offline, do podpisania pośredniego CA; nie trafia do klastra ani do Git |

Wniosek: **jedyny ręcznie wystawiony certyfikat w zasięgu Fluxa to #1.** Reszta to
publiczne kotwice zaufania (statyczne do 2033) albo materiał spoza klastra. To jest
uczciwa skala zysku z cert-managera dziś: jeden certyfikat, plus gotowość na
kolejnych konsumentów (Garage) i zasada „nowy certyfikat = `Certificate` w repo".

## Czy w ogóle budować (alternatywa „nie dodawaj")

**Wariant 0 — zostawić ręczny SealedSecret.** Zero nowych komponentów. Koszt: ręczna
ceremonia przy każdym wygaśnięciu, żadnego alertu przed wygaśnięciem — co właśnie
się zdarzyło: certyfikat wygasł 2026-12-24 bez żadnego sygnału, a odnowiony ręcznie
wygasa 2027-03-05 i też nic o tym nie zaalarmuje. Każdy
przyszły konsument (Garage) i tak wymusi cert-managera.

**Rozstrzygnięcie:** budujemy, bo właściciel postawił W1–W3 jako cel, a Garage
i tak będzie go wymagał. Budujemy **minimalnie**: jeden chart, jeden `ClusterIssuer`,
jeden `Certificate`, bez trust-managera, bez ACME, bez ingress-shim.

## Decyzje

### D1 — Instalacja

| Decyzja | Wybór | Uzasadnienie |
|---|---|---|
| Źródło | Oficjalny chart `cert-manager` z rejestru OCI (Open Container Initiative) `oci://quay.io/jetstack/charts` (HelmRepository `type: oci`) | Rekomendowane przez dokumentację cert-managera dla Fluxa; repo ma już HelmRepository OCI (`tekton`) |
| Wersja | **`v1.22.0`** (dokładny pin) | Wydana 2026-12-17; oficjalnie wspiera Kubernetes 1.34 → 1.38, testowana 1.34 → 1.37. 1.21 kończy się na 1.36 — odpada. Przypinamy `v1.22.0`, zgodnie z konwencją numeracji chartu jetstack. Sprawdzone 2026-12-25 na serwerze (`helm show chart`): tag `v1.22.0` istnieje, `kubeVersion: '>= 1.22.0-0'`, jedyna zależność `vault-issuer` jest za warunkiem `externalIssuers.vault` (domyślnie wyłączona). Zadanie 0 powtarza odczyt przed PR 1 |
| Łatki | Renovate (jak dla każdego chartu w repo) | Upstream ma otwarty tracker łatki 1.22.1; przyjdzie jako zwykły PR (pull request) Renovate — przegląd changelogu, zielony `validate`, merge. Żadnych osobnych reguł |
| CRD | Przez Helm: `crds.enabled: true`, `crds.keep: true` | Jedna ścieżka instalacji i aktualizacji (CRD są szablonami, więc Helm je aktualizuje). `crds.keep` (domyślne od 1.15, ustawione jawnie, #2) dodaje `helm.sh/resource-policy: keep` — odinstalowanie albo remediacja Fluxa nie skasuje CRD razem ze wszystkimi `Certificate`. Osobna Kustomization na CRD = drugi mechanizm robiący to samo (#13) |
| Namespace | `cert-manager`, PSA (Pod Security Admission) `restricted` | Chart ustawia non-root, `seccompProfile: RuntimeDefault`, `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`. Statycznie sprawdzone 2026-12-25 (`helm template` z wartościami z planu): wszystkie cztery workloady (controller, webhook, cainjector, startupapicheck) mają te pola. Prawdziwa kontrola admission (serwer) dopiero przy instalacji — jeśli coś nie spełni profilu, instalacja padnie głośno (#10), a nie po cichu |
| Leader election | `global.leaderElection.namespace: cert-manager` | Domyślnie `kube-system`; trzymamy wszystkie obiekty komponentu w jego namespace (#19) |
| Repliki | 1 × controller, 1 × webhook, 1 × cainjector, **bez PDB** (PodDisruptionBudget) | Zalecenia upstreamu (2/3/2 + PDB) celują w wysoką dostępność (HA, high availability), gdzie niedostępny webhook blokuje zapis zasobów cert-managera. Tu: certyfikaty 90 dni z odnowieniem 30 dni przed końcem — minuty niedostępności przy restarcie węzła nic nie psują. PDB przy 1 replice blokowałby drenowanie węzła przy aktualizacji Talosa. Brak wymagania HA = brak HA |
| Zasoby | requests/limits jak w planie (ok. 10m CPU, 32–64 Mi; limity 64–256 Mi) | Wzór z reszty repo (metallb, Traefik); weryfikacja `kubectl top` po tygodniu |
| ingress-shim | **wyłączony** (`--controllers=*,-ingress-shim`) | Egzekwuje D5 konfiguracją, a nie konwencją: adnotacja `cert-manager.io/cluster-issuer` na Ingressie po prostu nic nie zrobi. Mniej działającego kodu |
| `enableCertificateOwnerRef` | `false` (domyślne, jawnie) | Skasowanie `Certificate` (np. przy wycofaniu) nie kasuje Secretu — Traefik dalej serwuje certyfikat do końca ważności. Bezpieczniejszy rollback i ścieżka awaryjna (D4) |
| Ponowienia instalacji | `install.remediation.retries: -1`, `upgrade.remediation.retries: 3` | Patrz D2 (okno między CRD na świeżym bootstrapie). Ten sam wyjątek od konwencji „3" co w `generated-secrets-operator` |
| Metryki | `prometheus.servicemonitor.enabled: true` | Operator VictoriaMetrics konwertuje `ServiceMonitor` (wzór `generated-secrets-operator`). Konwersja dla tego komponentu jest niezweryfikowana — Zadanie 1 to sprawdza |
| Alerty | `PrometheusRule` w katalogu release + reguła rotacji CA w katalogu config | Wymaganie W3. Patrz D7 |

**Zmiany 1.22 względem 1.21, które nas dotyczą:**

- Domyślna krzywa ECDSA (Elliptic Curve Digital Signature Algorithm) zmieniła się
  z P-256 na P-384. **`Certificate` ustawia jawnie `algorithm: ECDSA, size: 384`**:
  polityka kryptograficzna właściciela (sekcja „Zgodność z polityką
  kryptograficzną") wyklucza nowe wdrożenia oparte wyłącznie na 256-bitowym ECC.
  P-384 jest też domyślne w 1.22, więc jawne ustawienie niczego nie odwraca — tylko
  uniezależnia nas od kolejnych zmian domyślnych (#2) i trzyma algorytm w jednym
  miejscu. Pośredni CA także jest P-384. Zgodność klientów: P-384 obsługują Go
  `crypto/x509`/`crypto/tls` (apiserver, Grafana, Headlamp), OpenSSL, Apple Security
  framework i współczesne przeglądarki; potwierdza to ceremonia (liście testowe P-384)
  i test konsumentów po przełączeniu.
- Certyfikaty z kluczem ECDSA/Ed25519 nie dostają już `key encipherment` w
  key usage. Bez znaczenia dla TLS z ECDHE — tak wygląda poprawny certyfikat ECDSA.
- **Domyślne `usages` nie zawierają `server auth`** — ustalone na żywo na liściu z
  PR 3 (#48), wbrew pierwotnemu założeniu tego dokumentu (dokumentacja upstream
  nadal podaje domyślne `digital signature`, `key encipherment`, `server auth`;
  release notes 1.22 pod tym kątem niesprawdzone). Odczyt 2026-12-25 23:22 UTC
  (00:22 czasu polskiego 2026-12-26):
  `kubectl get certificaterequest dev-home-wildcard-1 --namespace traefik-system
  --output 'jsonpath={.spec.usages}' --context admin@k8s` → pusto; liść z
  `.status.certificate` tego żądania, `openssl x509 -noout -ext
  keyUsage,extendedKeyUsage` → tylko `X509v3 Key Usage: critical` / `Digital
  Signature`, a samo `-ext extendedKeyUsage` → `No extensions in certificate`, czyli
  **brak EKU (Extended Key Usage)**. Dlatego `Certificate` ustawia `usages` jawnie
  (D4).
- Webhook waliduje ostrzej (duplikaty `dnsNames`/`ipAddresses`, `renewBefore`,
  `literalSubject`). Nasz `Certificate` ma dwa różne `dnsNames`, `renewBefore` (30 dni)
  mniejsze niż `duration` (90 dni) i nie używa `literalSubject`. Walidacja renderu
  (`flux-local` w CI, lokalnie `flux-local` albo `flate`) nie uruchamia webhooka — ewentualne odrzucenie wyjdzie dopiero przy reconcile PR 3
  jako czerwona Kustomization (głośno, bez wpływu na Traefika, który jeszcze nie
  używa nowego Secretu).

**Pułapki Talos/PSA:** brak specyficznych. Webhook jest osiągany przez apiserver
przez Service — tak samo jak działające już webhooki metallb i sealed-secrets.
`startupapicheck` (hook post-install) to Job, który musi przejść, zanim HelmRelease
będzie Ready — to jest bramka „webhook działa".

### D2 — Miejsce w grafie `flux/cluster/infrastructure.yaml`

Dwie Kustomizations, wzorem `metallb-release`/`metallb-config` i
`tekton-release`/`tekton-config`:

- **`cert-manager-release`** — `flux/infrastructure/cert-manager/release/`:
  Namespace, HelmRelease, `PrometheusRule`. `dependsOn: [sources]`.
- **`cert-manager-config`** — `flux/infrastructure/cert-manager/config/`:
  SealedSecret z kluczem pośredniego CA, `ClusterIssuer`, reguła rotacji CA, potem
  `Certificate` Traefika. `dependsOn: [cert-manager-release, sealed-secrets, traefik]`.

Dlaczego rozdział: `ClusterIssuer`/`Certificate` nie dadzą się zastosować, zanim
istnieją CRD i nie odpowiada webhook. `wait: true` na `cert-manager-release` czeka na
Ready HelmRelease, a ta — na `startupapicheck`. Flux ponawia aplikowanie
`cert-manager-config`, nie robi rollbacku Helma (to samo uzasadnienie co w
`2026-09-04-tekton-implementation.md`).

**Kluczowe: `Certificate` Traefika NIE może żyć w katalogu `traefik/`.** Wtedy
`traefik` musiałby zależeć od cert-managera, a cert-manager (przez CRD
`ServiceMonitor`/`PrometheusRule`) czeka na `victoria-metrics`, który zależy od
`traefik` — zakleszczenie na świeżym bootstrapie. Dlatego `Certificate` leży w
`cert-manager/config` (w namespace `traefik-system`), a `cert-manager-config` zależy od
`traefik` (namespace musi istnieć). Strzałki idą w jedną stronę.

**Zależność od `victoria-metrics` jest celowo niejawna** (ta sama decyzja co w
`generated-secrets-operator`): `PrometheusRule` leży w tej samej Kustomization co
HelmRelease. Na istniejącym klastrze CRD już są. Na świeżym bootstrapie dry-run
całego zestawu pada na `no matches for kind "PrometheusRule"`, więc HelmRelease nie
jest nawet tworzony; Flux ponawia co `interval`. Jawne `dependsOn: victoria-metrics`
dawałoby ten sam porządek, ale wiązałoby każdą zmianę cert-managera ze zdrowiem
całego łańcucha monitoringu (authentik, cloudnativepg…). Reguła rotacji CA w
`cert-manager-config` jest bezpieczna przechodnio: `cert-manager-config` zależy od
`cert-manager-release`, który bez tych CRD nie zostanie Ready.

**Okno między CRD:** oba CRD instaluje ten sam HelmRelease
`prometheus-operator-crds`, więc pojawiają się praktycznie razem — ale „praktycznie"
to nie gwarancja. Gdyby Flux zastosował zestaw, gdy `PrometheusRule` już istnieje,
a `ServiceMonitor` jeszcze nie, instalacja Helma padłaby; przy `retries: 3`
HelmRelease mógłby utknąć w stanie wymagającym ręcznego resetu (mutacja, wymaga
zgody). Dlatego `install.remediation.retries: -1` (jak w precedensie): instalacja
ponawia się do skutku, a prawdziwy błąd (np. naruszenie PSA) dalej jest widoczny jako
HelmRelease/Kustomization nie-Ready. Aktualizacje zostają przy `retries: 3`.

Konsekwencja na świeżym bootstrapie: przez kilka–kilkanaście minut Traefik serwuje
swój samopodpisany certyfikat zastępczy (brak Secretu w `tlsStore`), więc logowanie
OIDC i OAuth Grafany nie działa, aż `cert-manager-config` wystawi certyfikat.
Odzyskanie po awarii robi się kubeconfigiem admina (nie OIDC), więc to akceptowalne.

```d2
direction: down

sources
sealed-secrets
metallb-config
traefik
authentik: "authentik (… cloudnativepg)"
victoria-metrics: "victoria-metrics\n(CRD ServiceMonitor / PrometheusRule)"
cert-manager-release: "cert-manager-release\n(HelmRelease, PrometheusRule)"
cert-manager-config: "cert-manager-config\n(SealedSecret CA, ClusterIssuer,\nreguła rotacji CA, Certificate)"
garage: "garage (przyszłość)" {style.stroke-dash: 4}

traefik -> sources
traefik -> sealed-secrets
traefik -> metallb-config
victoria-metrics -> traefik
victoria-metrics -> authentik
cert-manager-release -> sources
cert-manager-release -> victoria-metrics: "niejawnie: CRD\nPrometheusRule / ServiceMonitor" {style.stroke-dash: 4}
cert-manager-config -> cert-manager-release
cert-manager-config -> sealed-secrets
cert-manager-config -> traefik: "namespace traefik-system"
garage -> cert-manager-release {style.stroke-dash: 4}
```

(Strzałka = „zależy od".)

### D3 — Issuer i klucz CA — **ROZSTRZYGNIĘTE: B2** (2026-12-25, decyzja Grzegorza)

Jeden `ClusterIssuer` typu CA, `jabbas-dev-home-ca`, z Secretem w namespace
`cert-manager` (cluster resource namespace), zawierającym **klucz pośredniego CA**
podpisanego przez `jabbas-ca`.

**Wariant B2 (wybrany):**

- Klucz (ECDSA P-384) i CSR (certificate signing request) pośredniego generowane na
  Macu Grzegorza, w lokalnym katalogu tymczasowym — **nigdy w workspace Jarvisa
  (współdzielony przez NFS)**.
- Klucz roota `jabbas-ca` eksportowany z OPNsense (System → Trust → Authorities →
  wiersz `jabbas-ca` → eksport klucza prywatnego) prosto do tego katalogu, użyty
  do jednego podpisu `openssl` i od razu kasowany. W OPNsense klucz zostaje.
- Rozszerzenia pośredniego: `basicConstraints = critical, CA:TRUE, pathlen:0`,
  `keyUsage = critical, keyCertSign, cRLSign`, `nameConstraints = critical,
  permitted;DNS:dev.home` + wykluczenie całych przestrzeni adresów IPv4 i IPv6.
- Ważność: do 2033-11-24 (przed rootem).
- Zaufanie u konsumentów **bez zmian** — łańcuch kończy się na tym samym `jabbas-ca`;
  Traefik serwuje liść + pośredni.
- Wyciek klucza z klastra (Secret w etcd, SealedSecret w Git odszyfrowywalny kluczem
  sealed-secrets) pozwala podrobić tylko `*.dev.home` — pod warunkiem, że klient
  egzekwuje ograniczenia nazw. Ceremonia sprawdza to wektorami negatywnymi na trzech
  weryfikatorach (OpenSSL 3, Go `crypto/x509`, Apple Security framework). **Wszystkie
  trzy wyniki są wymagane przed zapieczętowaniem klucza** — szczególnie Go, bo to
  weryfikator apiservera, Grafany i Headlampa; bez Go na Macu test idzie na serwer
  (same certyfikaty, bez kluczy). Brak wyniku któregokolwiek z trzech albo przyjęty
  wektor negatywny — stop i powrót do tej decyzji. „Niesprawdzone" dopuszczamy tylko
  dla weryfikatorów spoza ceremonii (Chrome, Firefox).
- Ceremonię wykonuje **wyłącznie Grzegorz**.

Uwaga z dokumentacji cert-managera: **CA Issuer nie sprawdza ograniczeń nazw przy
wystawianiu** — podpisze żądanie na dowolną nazwę; egzekwują je klienci. To jest
dokładnie ten model: ochronę daje certyfikat pośredni, nie cert-manager.

**Ważność pośredniego do 2033-11-24, nie krócej.** Dokumentacja cert-managera: CA
Issuer **wystawia liście, które przeżywają CA**, i nie odnawia ich po podmianie CA.
Krótszy pośredni wymagałby własnego kalendarza i ręcznego `cmctl renew`; zrównanie
z rootem sprowadza to do jednego zdarzenia — rotacji roota w 2033, która i tak musi
się odbyć. Przypomina o niej alert (D7). Odwołania certyfikatów (CRL — Certificate
Revocation List, OCSP — Online Certificate Status Protocol) nie ma w tym labie w
żadnym wariancie, więc długość życia pośredniego nie zmienia modelu odwołania.

**Odrzucone:**

| Wariant | Dlaczego nie |
|---|---|
| A — root `jabbas-ca` w klastrze | wyciek = podrobienie **dowolnej domeny** dla każdego urządzenia ufającego `jabbas-ca` (Mac, kontener Jarvisa systemowo, węzły dla `registry.home`) |
| B1 / B3 — pośredni tworzony w UI OPNsense / podpis w powłoce OPNsense | B1 najpewniej bez `nameConstraints` (skutek wycieku zbliżony do A); B3 wymaga niezweryfikowanego OpenSSL w powłoce OPNsense i i tak wyciągnięcia klucza z `config.xml` do pliku. B2 daje te same ograniczenia z narzędziami, które da się sprawdzić |
| C — nowy root wygenerowany przez cert-managera | wymiana zaufania wszędzie: `bootstrap/patch/oidc.yaml` (węzeł po węźle), `shared-secrets`, `flux-homeapps`, Mac, telefony, kontener Jarvisa; `registry.home` zostaje na starym roocie → dwa rooty w BuildKicie i na węzłach |
| D — ACME (Automatic Certificate Management Environment, Let's Encrypt), DNS-01 przez Cloudflare | `.home` nie jest domeną publiczną (ACME niemożliwe dla `*.dev.home`), split-horizon DNS wykluczony, `*.jabbas.eu` ma TLS na krawędzi Cloudflare i HTTP w tunelu. W repo nie ma tokenu DNS Cloudflare. Zmieniłby to tylko wymóg szyfrowania end-to-end do origin |

**Self-signed issuer bootstrapowy: nie.** Potrzebny tylko w wariancie C. Charty z
własnymi webhookami (Garage) przynoszą własne `Issuer` w swoim namespace.

**Jak klucz pośredniego trafia do klastra:** `kubectl create secret tls …
--dry-run=client -o yaml | kubeseal` na Macu (zakres `strict`: nazwa + namespace,
nie `cluster-wide`) → do Git trafia tylko SealedSecret → plaintext kasowany. Kopia
zapasowa klucza pośredniego jest zbędna: SealedSecret w Git odtwarza się kluczem
sealed-secrets (który przetrwa przebudowę klastra), a utratę można naprawić nowym
pośrednim podpisanym rootem z OPNsense. Klucz sealed-secrets nie jest regenerowany.

**Higiena po ceremonii (praktycznie, bez przesady):** katalog roboczy z `mktemp -d`
(poza iCloud, wykluczony z Time Machine przez `tmutil addexclusion`), eksport z
przeglądarki zapisany od razu do tego katalogu (a nie do `~/Downloads`), klucz
roota kasowany zaraz po podpisie, żadnego klucza w schowku ani w wierszu poleceń
(polecenia zawierają tylko ścieżki, więc historia powłoki jest czysta — sprawdzamy
`grep` na plikach historii zsh i bash, wzorcem, który nie występuje dosłownie we
własnym poleceniu), na koniec `rm -rf` katalogu. Jeśli eksport jednak wylądował w
`~/Downloads` i w tym czasie zrobiła się kopia Time Machine — usunąć ten plik ze
wszystkich kopii (przeglądarka Time Machine → plik → „Usuń wszystkie kopie
zapasowe…").

### D4 — Migracja certyfikatu Traefika bez przerwy w TLS

Nowy `Certificate` `dev-home-wildcard` w `traefik-system`, Secret
**`dev-home-wildcard-tls`** (inna nazwa niż dotychczasowa):

- `dnsNames: ["*.dev.home", "dev.home"]`, `commonName: "*.dev.home"` tylko dla
  czytelności (klienci ignorują CN, gdy jest SAN — Subject Alternative Name). Apeks
  `dev.home` jest w SAN obecnego certyfikatu (odczyt 2026-12-25), więc zostaje.
  **Warunek pokrycia SAN (stary ⊆ nowy):** każda nazwa z SAN obecnego certyfikatu
  (odczyt w Zadaniu 0) musi być pokryta przez SAN nowego — wprost albo przez
  `*.dev.home`, który pokrywa dokładnie jeden poziom (`grafana.dev.home` tak; apeks
  `dev.home` i `a.b.dev.home` nie). Nazwę niepokrytą, a mieszczącą się w `dev.home`,
  dopisujemy do `dnsNames`; nazwa spoza `dev.home` oznacza stop i decyzję (pośredni
  nie podpisze jej skutecznie).
- `duration: 2160h` (90 dni), `renewBefore: 720h` (30 dni) — jawnie.
- `usages: [digital signature, server auth]` — jawnie, bo 1.22 domyślnie nie dodaje
  `server auth` (D1, „Zmiany 1.22"). EKU `serverAuth` to forma, którą weryfikatory
  przetestowała ceremonia (liście testowe z `extendedKeyUsage = serverAuth`), i
  forma oczekiwana przez Apple/Safari (polityka `-p ssl`); zachowanie Apple wobec
  liścia bez EKU nie było sprawdzane. Go i OpenSSL przyjmują liść bez EKU, ale na
  tym nie polegamy. `key encipherment` pominięty: klucz ECDSA nie szyfruje (TLS
  używa ECDHE). Pośredni z ceremonii nie ma `extendedKeyUsage`, więc nie ogranicza
  EKU liścia. Dodane w Etapie 3b (PR #49) po wystawieniu liścia bez EKU w PR 3.
- `privateKey: {algorithm: ECDSA, size: 384, rotationPolicy: Always}` — uzasadnienie
  krzywej w D1 i w „Zgodność z polityką kryptograficzną"; nowy klucz przy każdym
  odnowieniu. To **jedyne miejsce**, gdzie ustawiony jest algorytm liścia
  (crypto-agility: zmiana algorytmu = edycja jednego pliku i odnowienie).

**Termin: obecny certyfikat jest ważny do 2027-03-05 20:58:58 GMT** (Kontekst).
Rollback do `dev-home-default-certificate` działa tylko do tej daty, więc migracja
ma bufor:

- **cel: PR 4 (przełączenie) scalony najpóźniej 2027-02-15** — zostaje ok. 18 dni,
  w których revert jest realnym rollbackiem;
- PR 5 (sprzątanie) dopiero po bramce sprzątania (niżej); jeśli stary certyfikat
  jest wtedy ważny krócej niż 14 dni, opis PR mówi wprost, że rollbackiem jest już
  tylko ścieżka awaryjna;
- termin Chrome/Edge 2027-03-15 z polityki kryptograficznej wypada 10 dni **po**
  wygaśnięciu obecnego certyfikatu.

**Kontyngencja (plan B):** jeśli 2027-02-15 PR 4 nie jest scalony (np. ceremonia się
opóźnia), Grzegorz **decyduje tego dnia** o kolejnym ręcznym odnowieniu z OPNsense,
tą samą drogą co 2026-12-25 — najlepiej już z nowym kluczem (ryzyka). To dotychczasowa
procedura, nie nowy mechanizm; znika w kroku 3 razem z SealedSecretem.

Trzy kroki, każdy osobnym PR:

1. **Obok** — `Certificate` dodany, nikt go nie używa. Sprawdzamy łańcuch offline
   (`openssl verify` względem `jabbas-ca`) i zbiór SAN.
2. **Przełączenie** — `tlsStore.default.defaultCertificate.secretName:
   dev-home-wildcard-tls`. Traefik przeładowuje konfigurację dynamicznie (provider
   Kubernetes CRD obserwuje Secrety), bez restartu podów. Stary SealedSecret dalej
   istnieje — rollback = revert jednej linii (do 2027-03-05, wyżej).
3. **Sprzątanie** — usunięcie `dev-home-default-certificate.yaml`. **Bramka
   sprzątania:**
   dopiero gdy (a) `notAfter` starego certyfikatu jest zapisany w opisie PR,
   (b) wymuszone odnowienie nowego certyfikatu (`cmctl renew`) przeszło i Traefik
   podjął nowy Secret bez restartu, (c) minęły 24 h bez błędów `x509`. Jedna droga:
   **`cmctl renew` jest wymagany** (#13) — czekanie 60 dni na pierwsze automatyczne
   odnowienie odsuwa sprzątanie, a dowodzi tej samej ścieżki.

**Rollback po kroku 3 i ścieżka awaryjna.** Revert kroku 3 odtwarza stary
SealedSecret, ale to rollback tylko do `notAfter` starego certyfikatu. Po tej dacie
(albo gdy cert-manager jest zepsuty) obowiązuje ścieżka awaryjna:

- Secret `dev-home-wildcard-tls` przeżywa awarię i nawet odinstalowanie
  cert-managera (`enableCertificateOwnerRef: false`) — Traefik serwuje go do jego
  `notAfter` (do 90 dni), co daje czas na naprawę cert-managera.
- W ostateczności: ręczne wystawienie liścia `*.dev.home` z pośredniego (jego klucz
  jest w klastrze — Grzegorz, odczyt Secretu za zgodą) albo z roota w OPNsense
  i zapieczętowanie go jak dawniej — tymczasowo, z zadaniem powrotu.

Przejęcie starej nazwy `dev-home-default-certificate` odrzucone: przez chwilę
dwóch właścicieli tego samego Secretu (kontroler sealed-secrets i cert-manager) —
dokładnie ta klasa błędu, którą repo usunęło 2026-09-09.

**Zaufanie się nie zmienia:** Talos OIDC (`authentik.dev.home`), Grafana OAuth,
Headlamp ufają `jabbas-ca`; serwer wysyła liść + pośredni, klient domyka łańcuch na
roocie. BuildKit i `OCIRepository` homebudget rozmawiają z `registry.home` (nie przez
Traefika) — nietknięte.

**Odnawianie:** cert-manager odnawia w 60. dniu, Traefik bierze nowy Secret sam.
Reflector niepotrzebny — Secret jest konsumowany tylko w `traefik-system`.

### D5 — Integracja z Ingressami: jedna oczywista droga

- **Hosty `*.dev.home` przez `traefik-internal`: nic nie robić.** Bez `spec.tls`, bez
  adnotacji — certyfikat domyślny pokrywa wszystko (dziś dokładnie tak działają
  wszystkie Ingressy w obu repo). Hosty muszą być jednopoziomowe
  (`<nazwa>.dev.home`) — wildcard nie pokrywa `a.b.dev.home`.
- **Hosty publiczne przez `traefik-external`: bez TLS** (Cloudflare), bez zmian.
- **Inny konsument TLS w klastrze** (np. usługa poza Traefikiem): jawny `Certificate`
  w namespace konsumenta z `issuerRef: ClusterIssuer/jabbas-dev-home-ca`. **Nie
  replikujemy kluczy prywatnych reflectorem** — każda kopia klucza to dodatkowe
  miejsce wycieku; reflector zostaje dla publicznego CA.
- Adnotacje `cert-manager.io/cluster-issuer` na Ingressach: **nie** — mnożyłyby
  certyfikaty per Ingress i drugi mechanizm robiący to samo (#13). ingress-shim jest
  wyłączony (D1), więc ta droga fizycznie nie istnieje.

### D6 — Dystrybucja zaufania: bez trust-managera

trust-manager rozwiązuje dystrybucję zmieniających się paczek CA (rotacja z okresem
nakładania się starego i nowego roota). Tu kotwica jest jedna, statyczna do 2033,
a mechanizm już działa (`shared-secrets` + reflector). Nowy komponent nie ma
wymagania → nie istnieje. **Wyzwalacz ponownej oceny:** rotacja roota (2033), kiedy
trzeba będzie trzymać dwa rooty naraz w wielu namespace'ach.

### D7 — Alerty (W3)

`PrometheusRule` `cert-manager` (katalog release; konwertowany na `VMRule`, trafia do
istniejącego Alertmanagera z e-mailem):

- `CertManagerCertificateNotReady` — `certmanager_certificate_ready_status{condition="False"} == 1` przez 15 min.
- `CertManagerCertificateExpiringSoon` — do wygaśnięcia < 14 dni (przy `renewBefore`
  30 dni oznacza to ponad 2 tygodnie nieudanych odnowień). Tylko serie z
  `certmanager_certificate_expiration_timestamp_seconds > 0` — metryka ma wartość 0,
  gdy certyfikat nie ma jeszcze `notAfter`, co inaczej dałoby fałszywy alarm.
- `CertManagerMetricsAbsent` — brak `up{namespace="cert-manager"} == 1` przez 30 min;
  bez tego dwa powyższe milkną razem z cert-managerem (#10).

**Etykiety: reguły `Certificate` grupują po `exported_namespace, name`, nie po
`namespace`.** Scrape cert-managera ma `honorLabels: false`, więc etykieta
`namespace` w `certmanager_certificate_*` to namespace scrape'owanego poda
(`cert-manager`), a eksportowaną przez cert-managera etykietę `namespace`
(namespace `Certificate`) scraper przy konflikcie przemianowuje na
`exported_namespace`. Odczyt 2026-12-25 23:23 UTC:
`kubectl get --raw '/api/v1/namespaces/victoria-metrics/services/vmselect-ingress:8481/proxy/select/0/prometheus/api/v1/query?query=certmanager_certificate_ready_status'
--context admin@k8s | jq -c '.data.result[].metric | {namespace, exported_namespace, name, condition}'`
→ trzy serie `{"namespace":"cert-manager","exported_namespace":"traefik-system","name":"dev-home-wildcard",…}`;
`VMServiceScrape` `cert-manager` bez `honorLabels` (domyślnie `false`), `ServiceMonitor`
`cert-manager` z `honorLabels: false`. Grupowanie po `namespace` działało, ale
adnotacje wskazywały `cert-manager/dev-home-wildcard` i błędny `--namespace` —
poprawione w Etapie 3b (PR #49). Zależność jest zapisana w komentarzu reguły: zmiana
`honorLabels` albo relabelingu wymaga równoczesnej zmiany reguł, bo bez
`exported_namespace` grupowanie po cichu scaliłoby serie po `name`, a adnotacje
pokazałyby pusty namespace. `up{namespace="cert-manager"}` opisuje sam pod, więc
zostaje przy `namespace`. Alertmanager grupuje po `namespace`, którego te alerty już
nie niosą — dziś bez skutku (jeden `Certificate`, jeden odbiorca); do rozważenia,
gdy routing ma rozdzielać po namespace `Certificate`.

**Przypomnienie o rotacji CA** — `PrometheusRule` `jabbas-ca-rotation`
(katalog config): `JabbasCaRotationDue`, wyrażenie `vector(time()) > <epoka>`, gdzie
epoka = `notAfter` pośredniego − 115 dni (dla 2033-11-24 00:00 UTC: **2006467200 =
2033-08-01 00:00 UTC**). cert-manager nie eksportuje metryki ważności CA, a eksporter
certyfikatów (blackbox, x509-exporter) byłby nowym komponentem dla jednej daty.
Statyczna data w Git, ta sama ścieżka alertów co reszta, zero nowej infrastruktury.
Dlaczego 115 dni: od dnia, w którym zostaje mniej niż 90 dni życia CA, nowo wystawiane
liście (90 dni) przeżywają pośredni; alert ma przyjść wcześniej, z ok. 25 dniami
zapasu. Opis alertu mówi, co zrobić: rotacja roota i pośredniego; do tego czasu
można skrócić `duration` liścia tak, by nie przekraczał pozostałego życia CA.
**Kryterium akceptacji:** reguła **załadowana przez vmalert** (niżej); zapytanie z
wyrażeniem dziś zwraca pusty wynik, a z epoką w przeszłości (kontrola pozytywna) —
wartość. Datę podbija się przy każdej rotacji CA (komentarz w pliku).

**Czy vmalert w ogóle ładuje reguły z namespace `cert-manager`.** Obiekt `VMRule` to
jeszcze nie załadowana reguła: operator VictoriaMetrics wybiera `VMRule` dla `VMAlert`
według `ruleSelector`, `ruleNamespaceSelector` i `selectAllByDefault` (oraz
`WATCH_NAMESPACE` operatora). Stan sprawdzony 2026-12-25:

- `flux/infrastructure/victoria-metrics/release.yaml` nie ustawia żadnego z tych pól;
  `VMAlert` `vm` (odczyt z klastra) ma `selectAllByDefault: true` z wartości
  domyślnych chartu `victoria-metrics-k8s-stack`, bez `ruleSelector` i
  `ruleNamespaceSelector`;
- deployment operatora nie ma zmiennej `WATCH_NAMESPACE`;
- według tabeli w dokumentacji operatora (`docs/resources/vmalert.md`, „Rules") ta
  kombinacja oznacza **wszystkie `VMRule` w klastrze**.

Wniosek: **bez etykiet i bez zmiany wartości `vm-stack`** — reguły z `cert-manager`
powinny zostać wybrane. Ale wszystkie 36 dzisiejszych `VMRule` leży w
`victoria-metrics`, więc ładowanie z innego namespace nie jest jeszcze potwierdzone
w praktyce, a cicha zmiana domyślnej wartości chartu przy aktualizacji wyłączyłaby
nasze alerty bez żadnego błędu (#10). Dlatego kryterium akceptacji obu PR-ów z
regułami (PR 1, PR 2) to **obecność naszych grup w `/api/v1/rules` vmalerta**
(odczyt przez proxy usługi `vmalert-vm:8080` w `kubectl get --raw`, bez mutacji), ze
stanem `health: ok` — nie samo istnienie obiektu `VMRule`. Jeśli grup nie ma:
najpierw diagnoza (status `VMRule`, logi operatora), potem ewentualnie jawne
`ruleNamespaceSelector: {}` w wartościach `vm-stack` osobnym PR.

Nazwy metryk i etykiet są weryfikowane w VictoriaMetrics: `up` w Zadaniu 1 planu,
`certmanager_certificate_*` po wystawieniu pierwszego `Certificate` (Zadanie 4) —
tam właśnie wyszło `exported_namespace` (wyżej).

## Zgodność z polityką kryptograficzną

Źródło: handoff Grzegorza „zabezpieczenie infrastruktury po ujawnieniach w
kryptoanalizie" (stan wiedzy 2026-12-25), tylko część dotycząca homelabu. Fakty z
handoffu są **danymi wejściowymi od właściciela, niezweryfikowanymi niezależnie**.
Reguły, które dotyczą tego projektu:

- nic nowego wyłącznie na 256-bitowym ECC (P-256, X25519, Ed25519); okres przejściowy
  P-384 albo RSA-3072, docelowo ML-KEM/ML-DSA;
- nowe certyfikaty z cert-managera: `privateKey: {algorithm: ECDSA, size: 384,
  rotationPolicy: Always}`;
- wymiana kluczy w TLS: hybryda `X25519MLKEM768` tam, gdzie się da;
- według handoffu Chrome i Edge od 2027-03-15 przestają ufać łańcuchom z kluczem CA
  ECDSA P-256 (**niezweryfikowane**, czy dotyczy także prywatnych rootów dodanych
  ręcznie do magazynu zaufania);
- sekrety w Git zaszyfrowane age/SOPS z X25519 traktować jako potencjalnie ujawnione
  w przyszłości („harvest now, decrypt later");
- crypto-agility: algorytm i rozmiar jako parametr w jednym miejscu, nie rozproszone.

**Łańcuch po wdrożeniu:**

| Element | Klucz | Skąd | Uwagi |
|---|---|---|---|
| Root `jabbas-ca` | RSA 4096, podpis SHA-512 | istniejący (OPNsense) | Według handoffu RSA-4096 jest bezpieczne; rotacja przed 2033 zostaje z powodu daty ważności, nie algorytmu |
| Pośredni `jabbas-dev-home-ca` | ECDSA P-384, podpis roota SHA-512 | ceremonia (D3) | |
| Liść `*.dev.home` | ECDSA P-384, `rotationPolicy: Always` | `Certificate` `dev-home-wildcard` | Jedyne miejsce, gdzie ustawiony jest algorytm liścia |

**Żaden klucz CA w łańcuchu nie jest P-256**, więc termin Chrome/Edge z 2027-03-15
nie dotyczy tego łańcucha niezależnie od tego, czy obejmuje prywatne rooty. Dla
porównania obecny liść (ręczny, z OPNsense) jest RSA 8192 — siłą mieści się w
regule przejściowej (P-384 albo RSA-3072), więc nie jest słaby. Różnice są dwie:
forma wymagana od **nowych** certyfikatów z cert-managera to `ECDSA, size: 384,
rotationPolicy: Always`, a klucz ręcznego liścia nie został wymieniony przy
odnowieniu 2026-12-25 (Ryzyka). Liść z cert-managera usuwa obie.

**Sealed Secrets.** Według handoffu kontroler sealed-secrets używa RSA; odczyt
2026-12-25 potwierdza, że publiczny certyfikat kontrolera to RSA 4096 (Zadanie 0 planu
powtarza odczyt). W repo nie ma SOPS (`grep` 2026-12-25, poza `docs/` i
`gotk-components.yaml`, gdzie SOPS występuje tylko w CRD Fluxa). Klucz pośredniego
trafia do repo **wyłącznie jako SealedSecret** (zaszyfrowany kluczem RSA 4096
kontrolera). **Ale:** sam klucz prywatny sealed-secrets leży w Git jako
`bootstrap/provision/00_sealed_secrets-secret.yaml.age`, zaszyfrowany age do odbiorcy
`ssh-ed25519` (czyli X25519) — to dokładnie przypadek „harvest now" z handoffu.
Ktoś z kopią historii repo i przyszłym atakiem na X25519 odszyfruje klucz
sealed-secrets, a nim każdy SealedSecret, w tym klucz pośredniego. Ograniczenie nazw
zawęża skutek do `*.dev.home` (dlatego pośredni, nie root, D3). Ponowne
zaszyfrowanie nie chroni historii; to dług poza tym planem (niżej), bez nowego
komponentu tutaj.

**Wymiana kluczy (post-quantum).** Stan odczytany 2026-12-25: w klastrze nie ma
żadnego `TLSOption` (`kubectl get tlsoptions.traefik.io --all-namespaces` → brak
zasobów), w repo nie ma `curvePreferences`; Traefik działa w wersji chartu 43.2.0
(aplikacja v3.8.1) na obu instancjach (repo na tej gałęzi pokazuje jeszcze 41.0.2 —
gałąź jest oparta na starszym `main`). `openssl s_client -groups X25519MLKEM768` na
`10.1.200.1:443` (`grafana.dev.home`) i na `kube.home:6443` wynegocjował
`X25519MLKEM768` (TLS 1.3) — domyślne ustawienia Go w Traefiku i apiserverze dają
hybrydę bez konfiguracji. To fakt do opisu PR 1, **nie kryterium akceptacji
cert-managera**: cert-manager nie wpływa na wymianę kluczy, tylko na klucz
certyfikatu. Ten plan nie dodaje żadnego `TLSOption` ani komponentu post-quantum.

**Poza tym łańcuchem (odczyt 2026-12-25, do osobnych zadań):** CA Kubernetesa
generowane przez Talosa (`O=kubernetes`, wystawca certyfikatu apiservera na
`kube.home:6443`) i sam certyfikat apiservera mają klucze **ECDSA P-256**. To łamie
regułę „nic nowego na P-256" przy następnej rotacji PKI Talosa i — jeśli termin
Chrome dotyczy prywatnych CA — nie ma znaczenia dla `kubectl`/`talosctl` (to nie
przeglądarki). Patrz dług.

## Ryzyka

| Ryzyko | Skutek | Ograniczenie |
|---|---|---|
| Któryś klient nie egzekwuje ograniczeń nazw | Wyciek klucza pośredniego groźniejszy niż zakładamy | Wektory negatywne w ceremonii: OpenSSL 3, Go `crypto/x509` (apiserver, Grafana, Headlamp), Apple Security (Safari, curl na macOS). Niesprawdzone: Chrome (własny weryfikator), Firefox (NSS) — oba według dokumentacji egzekwują. Porażka testu = powrót do D3 |
| Klient odrzuca łańcuch z ograniczeniami nazw | Przerwa logowania OIDC/OAuth po przełączeniu | Testy pozytywne w ceremonii i offline przed przełączeniem; przełączenie to revert jednej linii, Traefik przeładowuje w sekundach |
| Pośredni CA wygasa z rootem 2033-11-24; CA Issuer wystawia liście dłuższe niż CA | Po ok. 2033-08-26 nowe liście przeżywają łańcuch | Alert `JabbasCaRotationDue` od 2033-08-01 (D7); właściciel: Grzegorz |
| Wyciek klucza pośredniego (etcd, klucz sealed-secrets) | Fałszywe certyfikaty `*.dev.home` | Ograniczenie nazw; zakres `strict` SealedSecretu |
| Wyciek klucza roota przy ceremonii | Podrobienie dowolnej domeny | Eksport prosto do katalogu tymczasowego poza iCloud i Time Machine, skasowanie po podpisie, kontrola historii/schowka (D3) |
| Stary certyfikat wygasa 2027-03-05, bez alertu (poprzedni wygasł tak 2026-12-24) | Przerwa TLS na `*.dev.home`, jeśli migracja się nie zmieści; po tej dacie revert przełączenia albo sprzątania wraca na wygasły certyfikat | Cel: PR 4 do 2027-02-15; kontyngencja: decyzja Grzegorza 2027-02-15 o ręcznym odnowieniu z OPNsense (D4); bramka sprzątania + ścieżka awaryjna (D4) |
| Klucz liścia nie wymieniony przy odnowieniu 2026-12-25 (`tls.key` bez zmian; ten sam klucz jest w historii Gita jako SealedSecret) | Ujawnienie klucza sealed-secrets (np. „harvest now" na age/X25519, niżej) odsłania klucz obecnego liścia `*.dev.home` w całym okresie jego ważności | Liść z cert-managera ma nowy klucz P-384 przy każdym odnowieniu (`rotationPolicy: Always`) i nigdy nie trafia do Gita; przy ewentualnym ręcznym odnowieniu (kontyngencja) — nowy klucz |
| Klucz sealed-secrets w Git zaszyfrowany age/`ssh-ed25519` (X25519) | Przyszłe złamanie X25519 + kopia historii repo = odszyfrowanie wszystkich SealedSecretów, w tym klucza pośredniego | Ograniczenie nazw pośredniego do `dev.home`; rotacja i ponowne zaszyfrowanie — dług poza planem |
| Klient nie obsługuje ECDSA P-384 | Błąd TLS u starego urządzenia | P-384 obsługują Go, OpenSSL, Apple i współczesne przeglądarki; liście testowe P-384 w ceremonii; test konsumentów po przełączeniu (Zadanie 5) |
| vmalert nie ładuje reguł z `cert-manager` (selektory, zmiana domyślnej wartości chartu `vm-stack`) | Wszystkie alerty z D7 milczą bez błędu | Kryterium akceptacji: grupy widoczne w `/api/v1/rules` vmalerta (D7), powtarzane po każdej aktualizacji `vm-stack` |
| Świeży bootstrap: certyfikat pojawia się po `victoria-metrics` | Minuty bez zaufanego TLS na `*.dev.home` | Akceptowalne, opisane w D2 |
| Usunięcie Kustomization z żywymi obiektami | Prune całego inwentarza | Reguła z AGENTS.md: `prune: false` + `deletionPolicy: Orphan` osobnym, już zreconcilowanym commitem — gdy celem jest zachowanie obiektów |
| Dwie kopie `jabbas-ca` reflektowane do `grafana` | Nieokreślony właściciel Secretu | Zadanie 0 sprawdza; naprawa osobną zmianą w `flux-homeapps` |

## Etapy i zgody

| Etap | PR | Zawartość | Kto / status |
|---|---|---|---|
| 0 | — | Odczyty: obecny certyfikat (wystawca, `notAfter`, SAN, algorytm), hosty, sekrety TLS spoza Git, weryfikacja chartu `v1.22.0`, selektory vmalert, algorytmy łańcuchów i wymiana kluczy, klucz sealed-secrets | Jarvis (odczyty, `helm show`/`helm template` na serwerze); odczyt wartości Secretów tylko z [ZGODA] |
| 1a | PR 1 | `cert-manager-release` + HelmRepository + alerty | Jarvis przygotowuje, **merge: Grzegorz** |
| 1b | PR 2 | Ceremonia pośredniego CA (B2), SealedSecret, `ClusterIssuer`, reguła rotacji, `cert-manager-config` | **Decyzja podjęta (B2); ceremonia: wyłącznie Grzegorz** — Etap czeka już tylko na jej wykonanie. Gałąź i PR: Jarvis; merge: Grzegorz |
| 2a | PR 3 | `Certificate` obok | merge: Grzegorz; odczyt Secretu do weryfikacji łańcucha **pyta o zgodę** |
| 2b | PR 4 | Przełączenie `tlsStore` — **cel: najpóźniej 2027-02-15** (stary certyfikat ważny do 2027-03-05) | merge: Grzegorz; test logowania OIDC: Grzegorz. Niescalony 2027-02-15 → decyzja Grzegorza o ręcznym odnowieniu z OPNsense (kontyngencja, D4) |
| — | — | Wymuszone odnowienie (`cmctl renew`) | Grzegorz na Macu |
| 2c | PR 5 | Usunięcie SealedSecretu, aktualizacja `AGENTS.md` | po bramce sprzątania; merge: Grzegorz |

Każda mutacja klastra poza Gitem (`flux reconcile`, `cmctl renew`, `kubectl delete`)
i każdy odczyt wartości Secretu jest w planie oznaczony **[ZGODA]**. `flux reconcile`
to mutacja (adnotacja na obiekcie), więc nie jest wyjątkiem: domyślna droga po
merge'u to czekanie na `interval: 1m`, reconcile ręczny tylko z [ZGODA]. Na serwerze
Jarvisa są `flux` i `helm` (odczyt 2026-12-25); brakuje `kustomize`, `yq`,
`yamllint` i `go` — Zadanie 0 je instaluje albo zaznacza brak.

## Założenia i otwarte pytania

1. Obecny `dev-home-default-certificate`: odczytany 2026-12-25 po ręcznym odnowieniu —
   wystawca `jabbas-ca`, SAN `dev.home` + `*.dev.home`, RSA 8192, serial 33 (`0x21`),
   ważny do **2027-03-05 20:58:58 GMT**. Zadanie 0 powtarza odczyt (kolejne ręczne
   odnowienie z kontyngencji zmieni `notAfter`).
2. Czy na klastrze są ręcznie utworzone sekrety `kubernetes.io/tls` spoza Git —
   Zadanie 0. Każdy znaleziony dostaje wiersz w inwentaryzacji przed Etapem 2.
3. Która kopia `jabbas-ca` jest właścicielem Secretu w `grafana` — Zadanie 0.
4. Przyjęcie podów chartu `v1.22.0` przez admission PSA `restricted` (render
   statycznie zgodny), konwersja `ServiceMonitor`/`PrometheusRule` →
   `VMServiceScrape`/`VMRule` i załadowanie reguł przez vmalert — sprawdzane w
   Zadaniu 1.
5. Założenie: żadne urządzenie odwiedzające `*.dev.home` (stary telewizor, drukarka)
   nie ma problemu z ECDSA P-384 ani z ograniczeniami nazw.
6. Założenie (handoff, niezweryfikowane): RSA 4096 roota pozostaje bezpieczne do
   planowej rotacji w 2033; termin Chrome/Edge 2027-03-15 dotyczy kluczy CA P-256.
   Łańcuch z tego planu jest bezpieczny w obu odczytaniach (brak P-256 w CA).
7. Założenie: ograniczenie do `dev.home` wystarcza (przyszłe `*.home` w klastrze =
   nowy pośredni).

Co zmieniłoby plan: wymóg TLS end-to-end dla `*.jabbas.eu` (→ ACME albo Cloudflare
Origin CA); wymóg HA cert-managera (→ repliki + PDB); klient nieegzekwujący
ograniczeń nazw (→ powrót do D3).

## Dług i świadome pominięcia

- **Rotacja `jabbas-ca` i pośredniego przed 2033-08-26.** Właściciel: Grzegorz.
  Przypomnienie: alert `JabbasCaRotationDue` (e-mail od 2033-08-01). Wtedy ponownie
  ocenić trust-managera. Zostaje w tym terminie: RSA 4096 według handoffu jest
  bezpieczne, więc polityka kryptograficzna nie przyspiesza rotacji.
- **Kontyngencja terminu 2027-03-05** — jeśli PR 4 nie jest scalony 2027-02-15,
  decyzja Grzegorza o ręcznym odnowieniu z OPNsense (D4).

**Polityka kryptograficzna — osobne zadania, nie ten PR** (zasada crypto-agility
obowiązuje także w nich: algorytm i rozmiar w jednym miejscu, jak `privateKey` w
`Certificate`):

- **Jawny `TLSOption` z hybrydą post-quantum w Traefiku** — dopiero po sprawdzeniu
  domyślnego zachowania. Odczyt 2026-12-25 pokazał, że Traefik v3.8.1 bez `TLSOption`
  już negocjuje `X25519MLKEM768`; jawny `TLSOption` z `curvePreferences` miałby
  wartość głównie jako zabezpieczenie przed zmianą domyślnych, a źle ułożony wyłącza
  hybrydę (pułapka z handoffu).
- **Algorytmy CA Talosa i apiservera** — CA Kubernetesa i certyfikat apiservera są
  ECDSA P-256 (odczyt `kube.home:6443`). Do sprawdzenia także CA Talosa
  (`~/.talos/config`, u Grzegorza) i plan rotacji PKI Talosa na P-384 albo RSA-3072.
- **Klucz sealed-secrets w Git zaszyfrowany age do `ssh-ed25519`** (oraz
  `04_flux_secret.yaml.age`, `bootstrap/patch/provision-secret.yaml.age`) — decyzja:
  ponowne zaszyfrowanie kluczem age post-quantum albo innym odbiorcą, i czy rotować
  klucz sealed-secrets (co wymaga ponownego zapieczętowania wszystkich SealedSecretów).
  Ponowne zaszyfrowanie nie chroni historii Gita.
- **WireGuard na VyOS** — `PresharedKey` per peer (VyOS poza tym repo).
- **Podpisy JWT/OIDC w Authentik i Grafanie** — sprawdzić, jakiego algorytmu używają
  (nie zakładamy ES256); jeśli ES256, zejście na ES384 albo RSA-3072.
- **Pilotaż prywatnego CA z ML-DSA** — tylko śledzenie; czy cert-manager obsługuje
  ML-DSA — niezweryfikowane.
- Duplikat `jabbas-ca` w `flux-homeapps/internal-apps` — osobna zmiana w tamtym repo.
- `registry.home` dalej ręcznie (poza klastrem).
- Brak HA cert-managera — świadomie (D1).
- Ograniczenia nazw niesprawdzone w Chrome i Firefoksie (polegamy na ich dokumentacji).
- Historyczne zdanie w `2026-09-04-tekton-design.md` („cert-managera nie ma i nie
  jest potrzebny") zostaje jako zapis decyzji z tamtego czasu; ten dokument je zastępuje.
