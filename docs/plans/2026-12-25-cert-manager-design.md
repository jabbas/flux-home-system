# cert-manager w klastrze — design

Data: 2026-12-25
Status: projekt do akceptacji — **wymaga decyzji Grzegorza w punkcie D3** (klucz CA)

## Cel

Cel podany przez właściciela: **używać cert-managera zamiast ręcznie dodawanych
rzeczy** — ręcznie wystawianych i doklejanych certyfikatów oraz sekretów TLS
(Transport Layer Security), takich jak SealedSecret `dev-home-default-certificate`.

W praktyce oznacza to trzy wymagania, z których wynika każdy element tego projektu:

- **W1 — żadnego ręcznie wystawionego certyfikatu serwera w Git.** Certyfikat
  powstaje z deklaracji `Certificate` w repo, a nie z `openssl` na Macu i `kubeseal`.
- **W2 — automatyczne odnawianie**, bez kalendarza w głowie właściciela.
- **W3 — nieudane odnowienie nie przechodzi po cichu** (zasada #10): alert przychodzi
  na długo przed wygaśnięciem.

Poza celem (żeby nie rozdmuchać zakresu): zmiana zaufania urządzeń i węzłów,
certyfikaty poza klastrem (`registry.home`, Proxmox), PKI samego Talosa.

## Kontekst — stan faktyczny

- Talos, 3 węzły control-plane (`talos1-3`), Kubernetes 1.37, wszystko wdraża Flux
  z `main`. cert-managera nie ma (brak CRD — Custom Resource Definition —
  `certificates.cert-manager.io`).
- Traefik `traefik-internal` (`flux/infrastructure/traefik/release-internal.yaml`)
  ma `tlsStore.default.defaultCertificate.secretName: dev-home-default-certificate`.
  Ten Secret to SealedSecret (`cluster-wide`, typ `kubernetes.io/tls`) w
  `flux/infrastructure/traefik/dev-home-default-certificate.yaml`, wystawiony ręcznie
  przez prywatne CA (certificate authority, urząd certyfikacji) `jabbas-ca`.
- **Żaden Ingress w obu repozytoriach nie ma `spec.tls`.** Wszystkie hosty
  `*.dev.home` dostają certyfikat domyślny Traefika; publiczne `*.jabbas.eu` idą przez
  Cloudflare (TLS kończy się na krawędzi Cloudflare, tunel `cloudflared` dostarcza
  HTTP do `traefik-external`, który nie ma TLS w ogóle).
- `jabbas-ca`: RSA 4096, podpis SHA-512, `CN=jabbas-ca, O=Jabbas, L=Cracow,
  ST=Malopolska, C=PL`, ważny 2023-11-26 → **2033-11-25**. Publiczny certyfikat leży
  w repozytorium `container-registry` (`roles/prepare-os/files/jabbas-ca.crt`) oraz
  w `opencode-jarvis` (ten sam plik, instalowany jako systemowa kotwica zaufania
  w kontenerze Jarvisa).
- **Klucza prywatnego `jabbas-ca` nie ma w żadnym repozytorium dostępnym z tego
  serwera** (`flux-home-system`, `flux-homeapps`, `opencode-jarvis`). Certyfikat
  `registry.home` (zot, LXC 1002) został nim podpisany przy wdrożeniu rejestru
  2026-09-05, więc klucz istniał wtedy u Grzegorza — miejsce nieznane. Patrz D3.
- Sealed Secrets: klucz przywracany przy bootstrapie z
  `bootstrap/provision/00_sealed_secrets-secret.yaml.age`, nigdy nie regenerowany.
  Kontroler: HelmRelease `sealed-secrets-controller` w `kube-system`.
- Reflector replikuje sekrety między namespace'ami (`shared-secrets/jabbas-ca.yaml`
  → `grafana`, `ci`, `homebudget`).
- Metryki: VictoriaMetrics operator z konwerterem Prometheus włączonym
  (`disable_prometheus_converter: false`); CRD `ServiceMonitor`/`PrometheusRule`
  pochodzą z `prometheus-operator-crds` w Kustomization `victoria-metrics`.
  Precedens podłączenia nowego komponentu: `generated-secrets-operator/release.yaml`.
- DNS: właściciel nie chce split-horizon DNS; `.home` nie jest domeną publiczną.
- Operator Garage (`docs/research/garage-operator-analysis.md`) wymaga cert-managera
  dla swoich webhooków — przyszły konsument, nie cel tego wdrożenia.

## Inwentaryzacja ręcznie zarządzanego materiału TLS/CA

Przeszukane: `flux-home-system` (całe), `flux-homeapps` (lokalny klon),
`opencode-jarvis`. Na klastrze do potwierdzenia w Zadaniu 0 planu (lista sekretów
`kubernetes.io/tls` spoza Git, certyfikaty webhooków).

| # | Co | Gdzie | Rodzaj | Rozstrzygnięcie |
|---|---|---|---|---|
| 1 | Certyfikat `*.dev.home` (liść + klucz) | `flux/infrastructure/traefik/dev-home-default-certificate.yaml` | SealedSecret `kubernetes.io/tls`, ręcznie wystawiony | **ZASTĄPIĆ** `Certificate` `dev-home-wildcard` (Etap 2) |
| 2 | Publiczny cert `jabbas-ca` | `flux/infrastructure/shared-secrets/jabbas-ca.yaml` (Secret `ca.crt`, reflector → `grafana`, `ci`, `homebudget`) | kotwica zaufania | **ZOSTAWIĆ.** To nie jest certyfikat do wystawiania, tylko publiczny, statyczny (do 2033) punkt zaufania. cert-manager nie dystrybuuje zaufania; dokumentacja cert-managera wprost odradza używanie `ca.crt` z wystawionych sekretów jako trust store. Patrz D6 |
| 3 | Druga kopia `jabbas-ca` | `flux-homeapps/internal-apps/jabbas-ca.yaml` (dla Headlampa, reflector → `grafana`) | kotwica zaufania, duplikat | **ZOSTAWIĆ treść, usunąć duplikat — osobna zmiana w `flux-homeapps`, poza tym projektem.** Dwa źródła o tej samej nazwie mają auto-refleksję do `grafana` — łamie zasadę „jeden właściciel na obiekt"; do sprawdzenia w Zadaniu 0, która kopia faktycznie wygrywa |
| 4 | PEM `jabbas-ca` dla OIDC (OpenID Connect) apiservera | `bootstrap/patch/oidc.yaml` (`KubeAuthenticationConfig`) | kotwica zaufania w machine config Talosa | **POZA ZAKRESEM / ZOSTAWIĆ.** Talos konsumuje to przed istnieniem klastra i Fluxa; cert-manager nie zasila machine config. Przy rekomendowanym wariancie D3-B nic się tu nie zmienia |
| 5 | PEM `jabbas-ca` dla containerd | `bootstrap/patch/registry-home.yaml` (`RegistryTLSConfig`) | kotwica zaufania | **POZA ZAKRESEM / ZOSTAWIĆ** — jak #4 |
| 6 | Certyfikat serwera `registry.home` | repo `container-registry`, LXC 1002 | ręcznie wystawiony, poza klastrem | **POZA ZAKRESEM.** Host poza klastrem; cert-manager musiałby dostarczać sekret do LXC (nowy mechanizm synchronizacji). Celowo wykluczony też ograniczeniem nazw pośredniego CA (D3-B pozwala tylko na `dev.home`) |
| 7 | Konsumenci CA: Grafana (`extraSecretMounts`, `tls_client_ca`), Headlamp (`-oidc-ca-file`), `OCIRepository` homebudget (`certSecretRef`), BuildKit w `ci` | `grafana/release.yaml`, `tekton/ci/buildkit.yaml`, `flux-homeapps` | konsumenci kotwicy | **ZOSTAWIĆ** — przy D3-B łańcuch kończy się na tym samym `jabbas-ca` |
| 8 | Certyfikaty webhooków operatorów (sealed-secrets, metallb, CloudNativePG, VictoriaMetrics, Tekton, generated-secrets-operator) | generowane przez same charty/operatory | automatyczne, nie ręczne | **ZOSTAWIĆ.** Nie są ręczne, więc nie podlegają celowi; przepięcie ich na cert-managera uzależniłoby rdzeń infrastruktury od cert-managera w grafie bootstrapu bez żadnego zysku |
| 9 | PKI Talosa / Kubernetes (`bootstrap/secrets.yaml`, cert `kube.home`, etcd) | Talos | zarządzane przez Talos | **POZA ZAKRESEM** — własna rotacja Talosa |
| 10 | Kotwica w kontenerze Jarvisa / na Macu | `opencode-jarvis/roles/prepare-os/files/jabbas-ca.crt`, pęk kluczy macOS | kotwica zaufania | **POZA ZAKRESEM** — zmienia się tylko w wariancie D3-C |

Wniosek: **jedyny ręcznie wystawiony certyfikat w zasięgu Fluxa to #1.** Reszta to
publiczne kotwice zaufania (statyczne do 2033) albo materiał spoza klastra. To jest
uczciwa skala zysku z cert-managera dziś: jeden certyfikat, plus gotowość na
kolejnych konsumentów (Garage) i zasada „nowy certyfikat = `Certificate` w repo".

## Czy w ogóle budować (alternatywa „nie dodawaj")

**Wariant 0 — zostawić ręczny SealedSecret.** Zero nowych komponentów. Koszt: ręczna
ceremonia przy każdym wygaśnięciu (data nieznana — Zadanie 0 ją odczyta), żadnego
alertu przed wygaśnięciem, każdy przyszły konsument (Garage) i tak wymusi
cert-managera.

**Rozstrzygnięcie:** budujemy, bo właściciel postawił W1–W3 jako cel, a Garage
i tak będzie go wymagał. Budujemy **minimalnie**: jeden chart, jeden `ClusterIssuer`,
jeden `Certificate`, bez trust-managera, bez ACME, bez ingress-shim.

## Decyzje

### D1 — Instalacja

| Decyzja | Wybór | Uzasadnienie |
|---|---|---|
| Źródło | Oficjalny chart `cert-manager` z OCI `oci://quay.io/jetstack/charts` (HelmRepository `type: oci`) | Rekomendowane przez dokumentację cert-managera dla Fluxa; repo ma już OCI HelmRepository (`tekton`), Renovate je obsługuje |
| Wersja | Dokładny pin `vX.Y.Z` ustalany w Zadaniu 0 | Dokumentacja (Context7) pokazuje 1.21 (lipiec 2026) jako najnowszą z tabelą wsparcia do Kubernetes 1.36. Klaster ma 1.37 — trzeba sprawdzić, czy jest wydanie z 1.37 na liście „supported". Nie zgadujemy numeru |
| CRD | Przez Helm: `crds.enabled: true`, `crds.keep: true` | Jedna ścieżka instalacji i aktualizacji (CRD są szablonami, więc Helm je aktualizuje). `crds.keep` (domyślne od 1.15, ustawione jawnie, #2) dodaje `helm.sh/resource-policy: keep` — odinstalowanie albo remediacja Fluxa nie skasuje CRD razem ze wszystkimi `Certificate`. Osobna Kustomization na CRD = drugi mechanizm robiący to samo (#13) |
| Namespace | `cert-manager`, PSA (Pod Security Admission) `restricted` | Chart od 1.10 ustawia non-root, `seccompProfile: RuntimeDefault`, `allowPrivilegeEscalation: false`. Jeśli coś nie spełni `restricted`, instalacja padnie głośno (#10), a nie po cichu |
| Leader election | `global.leaderElection.namespace: cert-manager` | Domyślnie `kube-system`; trzymamy wszystkie obiekty komponentu w jego namespace (#19) |
| Repliki | 1 × controller, 1 × webhook, 1 × cainjector, **bez PDB** (PodDisruptionBudget) | Best practice upstreamu (2/3/2 + PDB) celuje w produkcję, gdzie niedostępny webhook blokuje zapis zasobów cert-managera. Tu: certyfikaty 90 dni z odnowieniem 30 dni przed końcem — minuty niedostępności w czasie restartu węzła nic nie psują. PDB przy 1 replice blokowałby drenowanie węzła przy aktualizacji Talosa. Brak wymagania HA = brak HA |
| Zasoby | requests/limits jak w planie (ok. 10m CPU, 32–64 Mi; limity 128–256 Mi) | Wzór z reszty repo (metallb, Traefik); weryfikacja `kubectl top` po tygodniu |
| ingress-shim | **wyłączony** (`--controllers=*,-ingress-shim`) | Egzekwuje D5 konfiguracją, a nie konwencją: adnotacja `cert-manager.io/cluster-issuer` na Ingressie po prostu nic nie zrobi. Mniej działającego kodu |
| `enableCertificateOwnerRef` | `false` (domyślne, jawnie) | Skasowanie `Certificate` (np. przy wycofaniu) nie kasuje Secretu — Traefik dalej serwuje certyfikat do końca ważności. Bezpieczniejszy rollback |
| Metryki | `prometheus.servicemonitor.enabled: true` | VictoriaMetrics operator konwertuje `ServiceMonitor` (wzór `generated-secrets-operator`) |
| Alerty | `PrometheusRule` z 3 regułami w katalogu release | Wymaganie W3. Patrz D7 |

**Pułapki Talos/PSA:** brak specyficznych. Webhook jest osiągany przez apiserver
przez Service — tak samo jak działające już webhooki metallb i sealed-secrets.
`startupapicheck` (hook post-install) to Job, który musi przejść, zanim HelmRelease
będzie Ready — to jest właśnie bramka „webhook działa".

### D2 — Miejsce w grafie `flux/cluster/infrastructure.yaml`

Dwie Kustomizations, wzorem `metallb-release`/`metallb-config` i
`tekton-release`/`tekton-config`:

- **`cert-manager-release`** — `flux/infrastructure/cert-manager/release/`:
  Namespace, HelmRelease, PrometheusRule. `dependsOn: [sources]`.
- **`cert-manager-config`** — `flux/infrastructure/cert-manager/config/`:
  SealedSecret z kluczem pośredniego CA, `ClusterIssuer`, potem `Certificate`
  Traefika. `dependsOn: [cert-manager-release, sealed-secrets, traefik]`.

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
`generated-secrets-operator`, inny mechanizm): `PrometheusRule` leży w tej samej
Kustomization co HelmRelease. Na istniejącym klastrze CRD już są. Na świeżym
bootstrapie dry-run całego zestawu pada na `no matches for kind "PrometheusRule"`,
więc HelmRelease nie jest nawet tworzony; Flux ponawia co `interval`, aż
`victoria-metrics` zainstaluje CRD — wtedy instaluje się wszystko naraz, a
`ServiceMonitor` z chartu już ma swoje CRD. Dzięki temu HelmRelease nie potrzebuje
nieograniczonych ponowień (`retries: -1` jak w `generated-secrets-operator`) —
wystarcza standardowe `retries: 3`. Komentarz w `kustomization.yaml` mówi to wprost.
Jawne `dependsOn: victoria-metrics` dawałoby ten sam porządek, ale wiązałoby każdą
zmianę cert-managera ze zdrowiem całego łańcucha monitoringu (authentik,
cloudnativepg…).

Konsekwencja na świeżym bootstrapie: przez kilka–kilkanaście minut Traefik serwuje
swój samopodpisany certyfikat zastępczy (brak Secretu w `tlsStore`), więc logowanie
OIDC i OAuth Grafany nie działa, aż `cert-manager-config` wystawi certyfikat. Odzyskanie
po awarii robi się kubeconfigiem admina (nie OIDC), więc to akceptowalne.

```d2
direction: down

sources
sealed-secrets
metallb-config
traefik
authentik: "authentik (… cloudnativepg)"
victoria-metrics: "victoria-metrics\n(CRD ServiceMonitor / PrometheusRule)"
cm-release: "cert-manager-release\n(HelmRelease, PrometheusRule)"
cm-config: "cert-manager-config\n(SealedSecret CA, ClusterIssuer, Certificate)"
garage: "garage (przyszłość)" {style.stroke-dash: 4}

traefik -> sources
traefik -> sealed-secrets
traefik -> metallb-config
victoria-metrics -> traefik
victoria-metrics -> authentik
cm-release -> sources
cm-release -> victoria-metrics: "niejawnie: CRD\nPrometheusRule / ServiceMonitor" {style.stroke-dash: 4}
cm-config -> cm-release
cm-config -> sealed-secrets
cm-config -> traefik: "namespace traefik-system"
garage -> cm-release {style.stroke-dash: 4}
```

(Strzałka = „zależy od".)

### D3 — Issuer i klucz CA — **decyzja Grzegorza**

Jeden `ClusterIssuer` typu CA, `jabbas-dev-home-ca`, z Secretem w namespace
`cert-manager` (cluster resource namespace). Pytanie brzmi: **jaki klucz w nim leży.**

| Wariant | Co trafia do klastra | Zaufanie u konsumentów | Promień rażenia przy wycieku | Koszt |
|---|---|---|---|---|
| **A** — istniejący root `jabbas-ca` | klucz roota (RSA 4096, ważny do 2033, bez ograniczeń nazw) | bez zmian | **każda domena świata** dla każdego urządzenia ufającego `jabbas-ca` (Mac, kontener Jarvisa ma go systemowo, węzły dla `registry.home`) | najmniejszy: jeden `kubeseal` |
| **B** — **pośrednie CA** podpisane offline przez `jabbas-ca`, z `nameConstraints` (tylko `dev.home`, zakaz adresów IP), `pathlen:0` | wyłącznie klucz pośredniego (ECDSA P-384) | **bez zmian** — łańcuch kończy się na tym samym `jabbas-ca`; Traefik serwuje liść + pośredni | tylko `*.dev.home` (ograniczenia nazw egzekwują Go, OpenSSL, przeglądarki, Apple) | jednorazowa ceremonia `openssl` na Macu (wymaga klucza roota), ok. 15 min |
| **C** — nowy root wygenerowany przez cert-managera (`selfSigned` → CA) | nowy root | **wszystko do wymiany**: `bootstrap/patch/oidc.yaml` (apply węzeł po węźle), `shared-secrets/jabbas-ca.yaml`, kopia w `flux-homeapps`, Mac, telefony/przeglądarki, kontener Jarvisa; `registry.home` zostaje na starym roocie → dwa rooty w BuildKicie i węzłach | jak A, ale dla nowego roota | duży, wielorepozytoryjny, z ryzykiem przerwy OIDC |
| **D** — ACME / Let's Encrypt, DNS-01 przez Cloudflare | token API Cloudflare | publiczne | — | **odrzucony**: `.home` nie jest domeną publiczną (ACME niemożliwe dla `*.dev.home`), split-horizon DNS jest wykluczony, a `*.jabbas.eu` ma TLS na krawędzi Cloudflare i HTTP w tunelu — w klastrze nie ma czego certyfikować publicznie. W repo nie ma też tokenu DNS Cloudflare. Zmieniłoby to tylko szyfrowanie origin end-to-end albo publiczne hosty serwowane bez Cloudflare |

**Rekomendacja: B.** Spełnia W1–W3 bez dotykania żadnej kotwicy zaufania i ogranicza
skutki wycieku klucza z klastra (sekret w etcd, SealedSecret w Git odszyfrowywalny
kluczem sealed-secrets) do `*.dev.home`. Uwaga z dokumentacji cert-managera:
**CA Issuer nie sprawdza ograniczeń nazw przy wystawianiu** — podpisze żądanie na
dowolną nazwę; egzekwują je klienci. To jest dokładnie ten model: ochronę daje
certyfikat pośredni, nie cert-manager.

**Ważność pośredniego: do 2033-11-24** (dzień przed rootem). Dokumentacja
cert-managera: CA Issuer **wystawia liście, które przeżywają CA**, i nie odnawia ich
po podmianie CA. Krótszy pośredni wymagałby własnego kalendarza i ręcznego
`cmctl renew`; zrównanie z rootem sprowadza to do jednego zdarzenia — rotacji roota
w 2033, która i tak musi się odbyć (dług, niżej). Odwołania certyfikatów (CRL/OCSP)
nie ma w tym labie w żadnym wariancie, więc długość życia pośredniego nie zmienia
modelu odwołania.

**Self-signed issuer bootstrapowy: nie.** Potrzebny tylko w wariancie C. Charty z
własnymi webhookami (Garage) przynoszą własne `Issuer` w swoim namespace.

**Jak klucz trafia do klastra (B):** ceremonia wyłącznie na Macu Grzegorza, w
katalogu tymczasowym na lokalnym dysku (**nigdy w workspace Jarvisa — jest
współdzielony przez NFS**): generacja klucza pośredniego → podpis kluczem roota →
`kubectl create secret tls … --dry-run=client -o yaml | kubeseal` (zakres `strict`:
nazwa + namespace, nie `cluster-wide`) → do Git trafia tylko SealedSecret → plaintext
kasowany. Kopia zapasowa klucza pośredniego jest zbędna: SealedSecret w Git
odtwarza się kluczem sealed-secrets (który przetrwa przebudowę klastra), a utratę
można naprawić nowym pośrednim podpisanym rootem. Klucz sealed-secrets nie jest
regenerowany.

**Co jeśli klucz roota jest niedostępny:** zostaje C (koszt wyżej) albo Wariant 0
do czasu rotacji roota. To jest punkt, w którym projekt czeka na Grzegorza.

### D4 — Migracja certyfikatu Traefika bez przerwy w TLS

Nowy `Certificate` `dev-home-wildcard` w `traefik-system`, Secret
**`dev-home-wildcard-tls`** (inna nazwa niż dotychczasowa):

- `dnsNames: ["*.dev.home"]` (apeks `dev.home` nie jest nigdzie używany; wszystkie
  hosty są jednopoziomowe), `commonName: "*.dev.home"` tylko dla czytelności
  (klienci go ignorują, gdy jest SAN).
- `duration: 2160h` (90 dni), `renewBefore: 720h` (30 dni) — jawnie, choć to też
  domyślne 1/3.
- `privateKey: {algorithm: ECDSA, size: 256, rotationPolicy: Always}` — nowy klucz przy
  każdym odnowieniu; wszyscy konsumenci (przeglądarki, Go, curl) obsługują ECDSA.

Trzy kroki, każdy osobnym PR (pull request), każdy odwracalny w sekundach:

1. **Obok** — `Certificate` dodany, nikt go nie używa. Sprawdzamy łańcuch offline
   (`openssl verify` względem `jabbas-ca`, ograniczenia nazw).
2. **Przełączenie** — `tlsStore.defaultCertificate.secretName: dev-home-wildcard-tls`.
   Traefik przeładowuje konfigurację dynamicznie (provider Kubernetes CRD obserwuje
   Secrety), bez restartu podów. Stary SealedSecret dalej istnieje — rollback =
   revert jednej linii.
3. **Sprzątanie** — usunięcie `dev-home-default-certificate.yaml` (Flux przytnie
   SealedSecret, a garbage collector — jego Secret).

Przejęcie starej nazwy `dev-home-default-certificate` odrzucone: przez chwilę
dwóch właścicieli tego samego Secretu (kontroler sealed-secrets i cert-manager) —
dokładnie ta klasa błędu, którą repo usunęło 2026-09-09.

**Zaufanie się nie zmienia** (wariant B): Talos OIDC (`authentik.dev.home`), Grafana
OAuth, Headlamp ufają `jabbas-ca`; serwer wysyła liść + pośredni, klient domyka
łańcuch na roocie. BuildKit i `OCIRepository` homebudget rozmawiają z `registry.home`
(nie przez Traefika) — nietknięte.

**Odnawianie:** cert-manager odnawia w 60. dniu, Traefik bierze nowy Secret sam.
Reflector niepotrzebny — Secret jest konsumowany tylko w `traefik-system`.

### D5 — Integracja z Ingressami: jedna oczywista droga

- **Hosty `*.dev.home` przez `traefik-internal`: nic nie robić.** Bez `spec.tls`, bez
  adnotacji — certyfikat domyślny pokrywa wszystko (dziś dokładnie tak działają
  wszystkie Ingressy w obu repo).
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
wymagania → nie istnieje. **Wyzwalacz ponownej oceny:** rotacja roota (2033) albo
wybór wariantu C, kiedy trzeba będzie trzymać dwa rooty naraz w wielu namespace'ach.

### D7 — Alerty (W3)

`PrometheusRule` `cert-manager` (konwertowany na `VMRule`, trafia do istniejącego
Alertmanagera z e-mailem):

- `CertManagerCertificateNotReady` — `certmanager_certificate_ready_status{condition="False"} == 1` przez 15 min.
- `CertManagerCertificateExpiringSoon` — do wygaśnięcia < 14 dni (przy `renewBefore`
  30 dni oznacza to ponad 2 tygodnie nieudanych odnowień).
- `CertManagerMetricsAbsent` — brak `up{namespace="cert-manager"} == 1` przez 30 min;
  bez tego dwa powyższe milkną razem z cert-managerem (#10).

Nazwy metryk i etykiet są weryfikowane w VictoriaMetrics przed uznaniem Etapu 1 za
zakończony (Zadanie 3 planu).

## Ryzyka

| Ryzyko | Skutek | Ograniczenie |
|---|---|---|
| Brak wydania cert-managera z Kubernetes 1.37 na liście „supported" | Brak gwarancji upstreamu | Zadanie 0 sprawdza; jeśli brak — decyzja Grzegorza (najnowsze wydanie, „supported-not-tested") |
| Klient odrzuca łańcuch z ograniczeniami nazw | Przerwa logowania OIDC/OAuth po przełączeniu | Weryfikacja offline przed przełączeniem; przełączenie to revert jednej linii, Traefik przeładowuje w sekundach |
| Pośredni CA wygasa z rootem 2033-11-24; CA Issuer wystawia liście dłuższe niż CA | Po 2033-08 liście mogą przeżyć łańcuch | Dług: rotacja roota przed 2033-08 (przypomnienie) |
| Wyciek klucza pośredniego (etcd, klucz sealed-secrets) | Fałszywe certyfikaty `*.dev.home` | Ograniczenie nazw; zakres `strict` SealedSecretu |
| Świeży bootstrap: certyfikat pojawia się po `victoria-metrics` | Minuty bez zaufanego TLS na `*.dev.home` | Akceptowalne, opisane w D2 |
| Usunięcie Kustomization z żywymi obiektami | Prune całego inwentarza | Reguła z AGENTS.md: `prune: false` + `deletionPolicy: Orphan` osobnym, już zreconcilowanym commitem — gdy celem jest zachowanie obiektów |
| Dwie kopie `jabbas-ca` reflektowane do `grafana` | Nieokreślony właściciel Secretu | Zadanie 0 sprawdza; naprawa osobną zmianą w `flux-homeapps` |

## Etapy i zgody

| Etap | PR | Zawartość | Kto |
|---|---|---|---|
| 0 | — | Odczyty: obecny certyfikat, sekrety TLS spoza Git, wersja chartu, klucze wartości; **decyzja D3** | Jarvis (odczyty), **Grzegorz (D3, wersja przy braku wsparcia 1.37)** |
| 1a | PR 1 | `cert-manager-release` + HelmRepository + alerty | Jarvis przygotowuje, **merge: Grzegorz** |
| 1b | PR 2 | Ceremonia pośredniego CA, SealedSecret, `ClusterIssuer`, `cert-manager-config` | **Ceremonia: wyłącznie Grzegorz** (klucz roota); merge: Grzegorz |
| 2a | PR 3 | `Certificate` obok | merge: Grzegorz; odczyt Secretu do weryfikacji łańcucha **pyta o zgodę** |
| 2b | PR 4 | Przełączenie `tlsStore` | merge: Grzegorz; test logowania OIDC: Grzegorz |
| 2c | PR 5 | Usunięcie SealedSecretu, aktualizacja `AGENTS.md` | merge: Grzegorz |

Każda mutacja klastra poza Gitem (`flux reconcile`, `kubectl delete`, odczyt wartości
Secretu) pyta o zgodę i jest tak oznaczona w planie. Flux nie jest zainstalowany na
serwerze Jarvisa — reconcile z Maca albo czekanie na `interval: 1m`.

## Założenia i otwarte pytania

1. **(Blokuje Etap 1b)** Gdzie jest klucz prywatny `jabbas-ca` i czy wolno go użyć do
   podpisania pośredniego CA? Wybór A / B / C.
2. Data wygaśnięcia i wystawca obecnego `dev-home-default-certificate` — odczyt
   w Zadaniu 0 (`openssl s_client`). Jeśli wygasa wkrótce, Etap 2 ma pierwszeństwo.
3. Czy na klastrze są ręcznie utworzone sekrety `kubernetes.io/tls` spoza Git —
   Zadanie 0. Każdy znaleziony dostaje wiersz w inwentaryzacji przed Etapem 2.
4. Wersja chartu wspierająca Kubernetes 1.37 — Zadanie 0.
5. Czy jakieś urządzenie w sieci (stary telewizor, drukarka) odwiedza `*.dev.home`
   i nie obsługuje ECDSA albo ograniczeń nazw? Założenie: nie.
6. Czy `nameConstraints` ma objąć coś poza `dev.home` (np. przyszłe `*.home` w
   klastrze)? Założenie: nie; rozszerzenie = nowy pośredni.

Co zmieniłoby plan: brak klucza roota (→ C albo 0); wymóg TLS end-to-end dla
`*.jabbas.eu` (→ ACME/Cloudflare Origin CA); wymóg HA cert-managera (→ repliki + PDB).

## Dług i świadome pominięcia

- **Rotacja `jabbas-ca` przed 2033-08** (root i pośredni wygasają 2033-11-24/25).
  Wtedy ponownie ocenić trust-managera.
- Duplikat `jabbas-ca` w `flux-homeapps/internal-apps` — osobna zmiana w tamtym repo.
- `registry.home` dalej ręcznie (poza klastrem).
- Brak HA cert-managera — świadomie (D1).
- Historyczne zdanie w `2026-09-04-tekton-design.md` („cert-managera nie ma i nie
  jest potrzebny") zostaje jako zapis decyzji z tamtego czasu; ten dokument je zastępuje.
