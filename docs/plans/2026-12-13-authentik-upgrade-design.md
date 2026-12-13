# Aktualizacja authentik 2026.5.4 → 2026.8.7 → 2026.11.0 — design i plan

Data: 2026-12-13. **Status: krok 0 i krok 1 (2026.8.7) wykonane i zweryfikowane (sekcja 6.2a); krok 2 (2026.11.0)
czeka na okres obserwacji (6.4).** Design + plan wykonania w jednym dokumencie — świadome połączenie, więc nazwa pliku
nie ma sufiksu `-implementation`. Sekcje 1–5 opisują stan **sprzed** wykonania (np. „Wersja na klastrze 2026.5.4”,
„firecrawl bez providera”); stan faktyczny po kroku 1 jest w 2.2a, 2.5 i 6.2a.
Klaster: Talos 1.14.0, Kubernetes 1.37.0, Flux 2.10.2, kontekst `admin@k8s`.
Zakres: HelmRelease `authentik-stack` (wrapper chart `flux/infrastructure/authentik/chart/`), pośrednio
`authentik-blueprints`, baza CloudNativePG `authentik-stack-db`, konfiguracja Renovate.

Oznaczenia w dokumencie:

- **[zweryfikowane]** — sprawdzone odczytem w repozytorium, na klastrze albo w artefaktach upstream (chart, `default.yml`).
- **[niezweryfikowane]** — pochodzi z fragmentów wyników wyszukiwania (notatki wydań authentik), nie z pełnego tekstu
  dokumentacji. Wymaga potwierdzenia przed wykonaniem (sekcja 10).

## 1. Streszczenie

1. Aktualizacja idzie **dwoma osobnymi krokami**: 2026.5.4 → **2026.8.7** (ostatni patch serii 2026.8, sprawdzony
   w `index.yaml` repozytorium chartów), a dopiero po okresie obserwacji → **2026.11.0**. Każdy krok to osobny pull
   request z `helm dependency update`, `Chart.lock` i `charts/authentik-<wersja>.tgz`.
2. **Przed krokiem 1 trzeba naprawić kopie zapasowe bazy (krok 0).** Cotygodniowe migawki CloudNativePG są robione
   klasą `democratic-csi` (sterownik NFS), a wolumeny bazy od przeniesienia na iSCSI używają sterownika
   `org.democratic-csi.iscsi`. Rozmiar migawki jest identyczny (218266624 bajtów) od 2026-10-05 do 2026-12-07, więc
   z dużym prawdopodobieństwem migawki **nie zawierają żywej bazy** (sekcja 3.4). Do czasu naprawy jedynym pewnym
   backupem jest logiczny zrzut `pg_dump`.
3. Chart upstream zmienia się między wersjami minimalnie (obraz, etykiety, kosmetyka szablonów konta usługi, ścieżki
   GeoIP w 2026.11.0). Ryzyko leży w aplikacji: migracje bazy, przepisany na Rust serwer i embedded outpost,
   wymagany od 2026.11 „Base URL”.
4. Kilka zapowiadanych pułapek **nas nie dotyczy** (zweryfikowane): brak schematów `t_*` (multi-tenancy), zero
   endpointów RAC (Remote Access Control), brak `AUTHENTIK_POSTGRESQL__CONN_OPTIONS`, embedded outpost ma
   `authentik_host: https://authentik.dev.home` (nie `localhost`), domyślne `listen.trusted_proxy_cidrs` już obejmuje
   `10.0.0.0/8`, czyli sieć podów Traefika.
5. Jedyna zmiana konfiguracji w kroku 1: jawne `AUTHENTIK_WEB__BASE_URL=https://authentik.dev.home` przez values
   (zweryfikowane renderem, że chart zamienia `authentik.web.base_url` na tę zmienną).
6. Wycofanie po migracji bazy jest możliwe **tylko przez odtworzenie bazy ze zrzutu** (ok. 20–30 minut niedostępności
   pojedynczego logowania, utrata zmian od chwili zrzutu). Rollback Helm do starego obrazu na zmigrowanej bazie jest
   zabroniony.

## 2. Kontekst

### 2.1 Jak authentik jest wdrożony [zweryfikowane]

| Element | Stan |
|---|---|
| Wrapper chart | `flux/infrastructure/authentik/chart/` — `Chart.yaml`: `version: 0.1.0`, `appVersion: "2026.5.4"`, dependency `authentik` `2026.5.4` z `https://charts.goauthentik.io`; `Chart.lock` z 2026-07-13; `charts/authentik-2026.5.4.tgz` |
| Własne szablony wrappera | `database.yaml` (Cluster CloudNativePG + ScheduledBackup), `secrets.yaml` (admin, klucz, sekrety OIDC), `job-recovery-emails.yaml` |
| HelmRelease | `authentik-stack` (namespace `authentik`), `reconcileStrategy: Revision`, `interval: 1m`, `timeout: 10m`, `install.remediation.retries: 3`, **sekcja `upgrade` pusta** — nieudany upgrade zostaje w stanie błędu, Flux nie robi automatycznego rollbacku (to jest pożądane, sekcja 7) |
| Kustomization Flux | `authentik` w `flux/cluster/infrastructure.yaml`: `timeout: 10m`, `wait: true`, `dependsOn`: `sources`, `cloudnativepg`, `traefik`, `reflector`, `authentik-blueprints`. Od `authentik` zależy `victoria-metrics` (a od niego `grafana`) |
| Wersja na klastrze | Deploymenty `authentik-stack-server` (2/2) i `authentik-stack-worker` (1/1), obraz `ghcr.io/goauthentik/server:2026.5.4`; HelmRelease `authentik-stack` i `authentik-blueprints` w stanie `Ready`, rewizja 87 |
| Zdrowie | Pody serwera mają 8 i 5 restartów, wszystkie ostatnie 21 godzin temu (równocześnie z restartem obu instancji bazy — wymiana obrazu PostgreSQL / operatora CloudNativePG w tej sesji). Od tego czasu stabilnie |
| Strategia wdrożenia | `RollingUpdate`, `maxSurge: 2`, `maxUnavailable: 0` (global) |

Values podchartu (fragment istotny dla aktualizacji):

- `global.env`: tylko `AUTHENTIK_HOST=https://authentik.dev.home` (dla embedded outpostu).
- `global.envFrom`: sekrety `authentik-stack-db-app` (generowany przez CloudNativePG), `authentik-stack-admin`,
  `authentik-stack-oidc-talos`, `authentik-stack-oidc-grafana`.
- `authentik.postgresql.*` przez `env://host`, `env://dbname`, `env://username`, `env://password`.
- **Nie ustawiamy**: `AUTHENTIK_POSTGRESQL__CONN_OPTIONS`, `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS`,
  `AUTHENTIK_WEB__BASE_URL`, `authentik.web.path` (domyślnie `/`) — `grep` po całym `flux/` nie znalazł żadnego z nich.
- `server.ingress`: `ingressClassName: traefik-internal`, host `authentik.dev.home`.
- `blueprints.configMaps`: dziewięć ConfigMap `authentik-blueprints-*` (recovery-flow, talos-oidc, headlamp-oidc,
  groups, users, victoria-metrics, grafana, tekton, outpost) — zgodnie z listą ConfigMap w namespace `authentik`.

### 2.2 Blueprinty, providery, outpost [zweryfikowane w repozytorium i w bazie]

| Blueprint | Tworzy | Status w bazie |
|---|---|---|
| `blueprint-talos-oidc.yaml` | scope mapping, provider OAuth2 „Talos Cluster”, aplikacja `talos-cluster` | `successful` |
| `blueprint-headlamp-oidc.yaml` | aplikacja `headlamp` wskazująca providera „Talos Cluster” | `successful` |
| `blueprint-grafana.yaml` | provider OAuth2 „Grafana OAuth”, aplikacja `grafana`, policy binding | `successful` |
| `blueprint-tekton.yaml` | provider proxy „Tekton Proxy” (`forward_single`, `https://tekton.dev.home`), aplikacja, policy binding | `successful` |
| `blueprint-victoria-metrics.yaml` | provider proxy „Victoria Metrics Proxy” (`forward_single`, `https://vmui.dev.home`), aplikacja, policy binding | `successful` |
| `blueprint-outpost.yaml` | embedded outpost: `authentik_host: https://authentik.dev.home`, providery: Victoria Metrics Proxy, Tekton Proxy | `successful` |
| `blueprint-groups.yaml`, `blueprint-users.yaml`, `blueprint-recovery-flow.yaml` | grupy, użytkownik, flow odzyskiwania, domyślny brand | `successful` |

- Wszystkie 37 instancji blueprintów (także domyślne i systemowe) mają status `successful`.
- **Żaden blueprint nie tworzy endpointów RAC**; tabela `authentik_providers_rac_endpoint` jest pusta (0 wierszy).
- Jedyny outpost to `authentik Embedded Outpost` (typ `proxy`, działa w procesie serwera — wersja outpostu zawsze
  równa wersji serwera, nie ma osobnych Deploymentów outpostów do aktualizacji).
- Middleware forwardAuth (Traefik): `tekton-pipelines/authentik-auth`, `victoria-metrics/authentik-auth`,
  `firecrawl/firecrawl-firecrawl-stack-authentik-auth`; wszystkie wskazują
  `http://authentik-stack-server.authentik.svc.cluster.local/outpost.goauthentik.io/auth/traefik`
  z `trustForwardHeader: true`.

Obserwacja poboczna: aplikacja `headlamp` w bazie **nie ma providera** (`provider` = pusty). Provider w authentik może
należeć tylko do jednej aplikacji; „Talos Cluster” jest przypięty do `talos-cluster`, więc przypisanie z
`blueprint-headlamp-oidc.yaml` nie zostaje. Logowanie do Headlampa działa mimo to, bo Headlamp używa klienta OIDC
(OpenID Connect) providera „Talos Cluster” bezpośrednio. **Rozwiązane (2026-12-13):** kafelek „Headlamp” jest teraz
launcherem z `meta_launch_url` (bez providera), więc prowadzi do Headlampa.

### 2.2a Stan po kroku 1 [zweryfikowane 2026-12-13]

- Dodane po zakończeniu planowania: provider proxy „Firecrawl Proxy” (`blueprint-firecrawl.yaml`, grupa
  `firecrawl-admins`, `meta_launch_url` na `/admin/queues`) — razem 41 instancji blueprintów, wszystkie `successful`;
  outpost ma trzech providerów (Victoria Metrics, Tekton, Firecrawl).
- **OAuth2/OIDC wymaga jawnych `grant_types`.** Od 2026.8 `/authorize` odrzuca grant spoza listy providera
  (`invalid_request`), a blueprint bez tego pola dostaje pustą listę domyślną — logowanie psuje się tuż po
  przekierowaniu i nic tego nie zgłasza w statusie blueprintu. Naprawione dla Grafany i Talosa
  (`[authorization_code, refresh_token]`); to dodatkowy warunek kroku 2 i każdego nowego providera OAuth2.

### 2.3 Sieć między Traefikiem a authentikiem [zweryfikowane]

- Dwa DaemonSety Traefik v3.8.1 w `traefik-system` (`traefik` → 10.1.200.0, `traefik-internal` → 10.1.200.1),
  **bez `hostNetwork`**; pody mają adresy z sieci podów (np. 10.244.0.75, 10.244.1.98, 10.244.2.196).
- Sieć podów: węzły `talos1` 10.244.2.0/24, `talos2` 10.244.1.0/24, `talos3` 10.244.0.0/24 (cała pula to w praktyce
  10.244.0.0/16 — domyślna Talos; sama wartość `podSubnets` w konfiguracji Talos nie była odczytywana).
- Ingress `authentik-stack-server` jest obsługiwany przez `traefik-internal`, ruch idzie do Service ClusterIP
  `authentik-stack-server`; adres **połączenia TCP** (peer) widziany przez authentika to adres poda Traefika
  (10.244.x.y).
- Usługi `traefik` i `traefik-internal` mają `externalTrafficPolicy: Cluster` (to wartość domyślna, nie ustawienie w
  repozytorium — zmiana na `Local` zmieniłaby tę analizę), więc **adres klienta jest tracony już przed Traefikiem**
  (kube-proxy robi SNAT). Pole `remote` w logach authentika pochodzi z **nagłówka `X-Forwarded-For`**, który Traefik
  dokłada po SNAT, więc dla żądań z przeglądarki to 10.244.2.0 lub 10.244.2.1 (adres bramy węzła), a `scheme` to
  `https`. Oba zdania są prawdziwe naraz: peer to pod Traefika, a `remote` to wartość z nagłówka, której authentik
  używa tylko wtedy, gdy peer jest na liście zaufanych sieci. To stan sprzed aktualizacji; aktualizacja go nie poprawi
  i nie pogorszy, ale daje wskaźnik kontrolny (sekcja 6.3).
- Uwaga o zaufaniu: domyślne `10.0.0.0/8` obejmuje nie tylko pody (10.244.0.0/16), ale też sieć domową (10.1.x, w tym
  adresy MetalLB 10.1.200.x), więc każdy pod w klastrze mógłby podszyć się pod adres klienta, wysyłając
  `X-Forwarded-For` wprost do usługi authentika. To stan istniejący i nie blokuje aktualizacji; wariant 5 z sekcji 4
  przestaje być przez to wyłącznie kosmetyką (sekcja 9).
- Traefik ma `forwardedHeaders.trustedIPs=10.1.255.2,185.170.224.141` na wejściu `web` — dotyczy zaufania Traefika do
  nagłówków od klienta, nie zaufania authentika do Traefika.

### 2.4 Baza danych [zweryfikowane]

- Cluster CloudNativePG `authentik-stack-db`: 2 instancje, `Cluster in healthy state`, primary `authentik-stack-db-1`
  (talos2), replika `authentik-stack-db-2` (talos3).
- Obraz `ghcr.io/cloudnative-pg/postgresql:18.4-system-trixie`; `select version()` → PostgreSQL 18.4.
- Rozmiar bazy `authentik`: 164 MB. PVC `authentik-stack-db-1/2`: 2Gi, StorageClass `zfs-iscsi-db`, sterownik
  `org.democratic-csi.iscsi`.
- Schematy `t_*`: **brak** (zapytanie `select nspname from pg_namespace where nspname like 't\_%'` zwraca pusto);
  `authentik_tenants_tenant` ma jeden wiersz (domyślny tenant `public`).
- Kopie zapasowe — patrz 3.4 (problem).

### 2.5 Pozostałe ustalenia [zweryfikowane]

- `https://firecrawl.dev.home/admin` zwraca 404 ze stroną „Not Found” authentika (`x-powered-by: authentik`,
  wersja 2026.5.4). Przyczyna: Ingress `firecrawl-firecrawl-stack-ui` (ścieżki `/admin` i `/queues`) ma middleware
  forwardAuth, ale w authentik **nie istnieje żaden provider ani aplikacja dla `firecrawl.dev.home`** (w bazie jest
  tylko pięć aplikacji: tekton, victoria-metrics, headlamp, talos-cluster, grafana), a embedded outpost zna wyłącznie
  Tekton Proxy i Victoria Metrics Proxy. Outpost nie dopasowuje hosta, żądanie
  `/outpost.goauthentik.io/auth/traefik` trafia do routera aplikacji authentik, który odpowiada 404, a Traefik
  przekazuje tę odpowiedź klientowi. Middleware istnieje od 2026-09-06, więc 404 jest **sprzed zmian w tej sesji**
  i nie ma związku z aktualizacją. **Naprawione (2026-12-13, po kroku 1):** trzy kroki z AGENTS.md (blueprint,
  rejestracja w `blueprints.configMaps`, provider w `blueprint-outpost.yaml`). Dodatkowo, niezależnie od
  authentika: Firecrawl 2.11 wyłącza trasy administracyjne bez `BULL_AUTH_KEY`, a `/admin/` samo w sobie nie jest
  trasą aplikacji. Panel kolejek serwuje wewnętrzny listener (`ADMIN_INTERNAL_PORT=3003`, osobny Service i trasa
  `/admin` za forwardAuth, repozytorium `flux-homeapps`); adres panelu: `https://firecrawl.dev.home/admin/queues`.
  Wewnętrzny listener nie sprawdza klucza, więc dostępu pilnuje wyłącznie Authentik (każdy pod w klastrze sięga do
  `:3003` bez niego).
- W logach serwera co kilka sekund widać `302` dla `tekton.dev.home` z jednej przeglądarki oraz ostrzeżenia
  `failed to save session: context canceled` od Tekton Proxy — wygląda na kartę przeglądarki z wygasłą sesją,
  odpytującą dashboard. Nie blokuje; warto odróżnić od nowych błędów po aktualizacji.

## 3. Analiza zmian

### 3.1 Dostępne wersje [zweryfikowane w `https://charts.goauthentik.io/index.yaml`]

2026.5.0, 2026.5.2–2026.5.6, 2026.8.0–**2026.8.7**, **2026.11.0** (brak 2026.11.x na 2026-12-13; chart 2026.11.0
opublikowany 2026-12-04, 2026.8.7 — 2026-11-25). Cel kroku 1: **2026.8.7**.

Przejście przez 2026.5.6 nie jest potrzebne: wymóg upstream dotyczy kolejnych wydań głównych (2026.5 → 2026.8 →
2026.11), nie patchy [niezweryfikowane: dokładne brzmienie zasady].

### 3.2 Różnice chartu upstream [zweryfikowane — `diff` rozpakowanych chartów i `helm template` wrappera]

Robocze kopie: `$TMPDIR/opencode/upstream-<wersja>/`, `$TMPDIR/opencode/authentik-chart-<wersja>/`,
rendery `$TMPDIR/opencode/render-<wersja>/`. Repozytorium nie było modyfikowane.

2026.5.4 → 2026.8.7:

- Zależność `postgresql` (Bitnami) 18.7.9 → 18.8.17 — **u nas wyłączona** (`postgresql.enabled: false` domyślnie),
  bez wpływu.
- `templates/server/deployment.yaml`, `templates/worker/deployment.yaml`: `automountServiceAccountToken` renderowany
  tylko dla wartości logicznej; `envFrom` z sekretem chartu tylko gdy `authentik.enabled` lub
  `authentik.existingSecret.secretName` (u nas `authentik.enabled: true` domyślnie — bez zmian); przebudowany wybór
  `serviceAccountName` workera (wynik ten sam: `"authentik"`).
- Domyślny tag obrazu PostgreSQL subchartu 17.10 → 17.11 (nieużywany).
- **Render naszego wrappera różni się wyłącznie**: obrazem (`server:2026.8.7`), etykietami
  `helm.sh/chart`/`app.kubernetes.io/version`, adnotacją `checksum/secret` i cudzysłowem przy `serviceAccountName`.
  Service, Ingress, Secret (poza etykietami), Cluster CloudNativePG i Job bez zmian.

2026.8.7 → 2026.11.0:

- Ścieżki GeoIP: `GeoLite2-City.mmdb`/`GeoLite2-ASN.mmdb` → `dbip-city-lite.mmdb`/`dbip-asn-lite.mmdb` (zmienia się
  sekret chartu i `checksum/secret`). Bez wpływu na działanie: jeśli pliku nie ma, funkcje GeoIP są wyłączone.
- Poza tym tylko obraz i etykiety.

### 3.3 Zmiany w aplikacji i ich dotyczenie nas

| Zmiana (źródło) | Dotyczy nas? | Dowód / działanie |
|---|---|---|
| Upgrade tylko kolejno 2026.5 → 2026.8 → 2026.11 [niezweryfikowane] | tak | dwa kroki |
| 2026.8: nagłówki `X-Forwarded-*` honorowane tylko z `listen.trusted_proxy_cidrs` [niezweryfikowane co do szczegółów] | nie wymaga zmian | [zweryfikowane] domyślne `trusted_proxy_cidrs` w `default.yml` 2026.5.4, 2026.8.7 i 2026.11.0: `127.0.0.0/8, 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, fe80::/10, ::1/128` — pody Traefika (10.244.x.y) są w `10.0.0.0/8`. Kontrola po kroku 1: sekcja 6.3 |
| 2026.8: nowe ustawienie Base URL, zalecane; 2026.11: wymagane („No base URL is configured”), migracja próbuje uzupełnić z `AUTHENTIK_WEB__BASE_URL` lub z `authentik_host` embedded outpostu [niezweryfikowane] | tak | [zweryfikowane] `default.yml` 2026.8.7 i 2026.11.0 ma `web.base_url: ""`; render potwierdza, że `authentik.authentik.web.base_url` daje `AUTHENTIK_WEB__BASE_URL` w sekrecie `authentik-stack`. Embedded outpost ma `authentik_host: https://authentik.dev.home`, więc nawet bez zmiennej migracja miałaby skąd wziąć wartość. Ustawiamy jawnie w kroku 1 (#2 „explicit”) i sprawdzamy w interfejsie |
| Deprecated `AUTHENTIK_POSTGRESQL__CONN_OPTIONS` [niezweryfikowane] | nie | nie ustawiamy |
| Serwer i proxy outpost przepisane z Go na Rust; regresje: WebSocket RAC, embedded outpost z `authentik_host=https://localhost` → `InvalidIssuer`, poprawka ścieżki web w 2026.8.x [niezweryfikowane] | częściowo | nie używamy RAC; `authentik_host` nie jest `localhost`; `web.path` = `/`. Ryzyko ogólne przepisania (forwardAuth, sesje) — weryfikacja w 6.3 |
| CLI nie przyjmuje hasła jako argumentu; usunięto opcję WebAuthn „Prevent duplicate devices” [niezweryfikowane] | raczej nie | żaden szablon wrappera nie wywołuje CLI z hasłem [do potwierdzenia przy przeglądzie `job-recovery-emails.yaml`]; blueprinty nie ustawiają opcji WebAuthn |
| 2026.11: usunięcie multi-tenancy, upgrade staje przed migracjami przy schematach `t_*`, obejście `AUTHENTIK_TENANTS__ACKNOWLEDGE_REMOVAL=true` [niezweryfikowane] | nie | [zweryfikowane] brak schematów `t_*`; `default.yml` 2026.11.0 nie ma już sekcji `tenants` |
| 2026.11: endpointy RAC → devices, model `authentik_providers_rac.endpoint` usunięty [niezweryfikowane] | nie | 0 endpointów, żaden blueprint ich nie tworzy |
| 2026.11: zmiany API (parametr `attributes`, format diagramu flow, license forecast, `sub` w Platform SSO) [niezweryfikowane] | raczej nie | nie mamy klientów API poza samym authentikiem i blueprintami |
| 2026.11: JIT PostgreSQL wyłączany dla własnego użytkownika bazy [niezweryfikowane] | prawdopodobnie bez wpływu | `jit` jest parametrem ustawialnym przez użytkownika; właściciel bazy `authentik` powinien móc go ustawić. Kontrola w logach migracji |
| 2026.11.0: regresja — zapis pola `target` odczytanego z API powiązań polityk kończy się błędem 400 [niezweryfikowane] | niskie | dotyczy edycji w interfejsie/API; nasze policy bindings tworzą blueprinty. Kontrola: status blueprintów po kroku 2. Rozważyć czekanie na 2026.11.1 (decyzja w sekcji 13) |
| 2026.11: podpis tokenów OAuth2/OIDC certyfikatami ML-DSA, niewymuszony [niezweryfikowane] | nie | nic nie zmieniamy |
| **Nowe ustalenie (2026-12-13, rozwiązane przed krokiem 1: `user.groups.all()`):** w logu serwera 2026.5.4 ostrzeżenie `User.ak_groups is deprecated and will be removed in a future version … use User.groups`; źródło: scope mapping „Kubernetes Groups Mapping” w `blueprint-talos-oidc.yaml` (linia 23: `user.ak_groups.all()`) | **średnie** | nie wiadomo, w której wersji `ak_groups` zostanie usunięte (może już 2026.8 lub 2026.11) — jeśli tak, claim `groups` dla „Talos Cluster” (OIDC dla `kubectl`/Headlampa) przestanie działać albo wywoła błąd. Warunek wstępny przed krokiem 1: zweryfikować w notatkach wydań 2026.8 i 2026.11 (sekcja 10, punkt 11) i zmienić na `user.groups.all()` w osobnym pull requeście z weryfikacją claimu (logowanie przez Headlampa lub `kubectl oidc-login`), jeśli zmiana jest bezpieczna w 2026.5.4 |
| Zgodność z PostgreSQL 18.4 [niezweryfikowane oficjalnie] | niskie | 2026.5.4 działa na 18.4 od tygodni; bundlowany subchart używa 17.x — brak oficjalnego potwierdzenia dla 18 |

### 3.4 Kopie zapasowe bazy — problem do usunięcia przed aktualizacją [zweryfikowane, wniosek wysoce prawdopodobny]

- `database.snapshotClassName: democratic-csi` w `values.yaml` → `Cluster.spec.backup.volumeSnapshot.className`.
- VolumeSnapshotClass `democratic-csi` ma sterownik `org.democratic-csi.nfs`; istnieje też `democratic-csi-iscsi`
  (`org.democratic-csi.iscsi`), używana np. przez `homebudget-db`.
- PV `authentik-stack-db-2`: sterownik `org.democratic-csi.iscsi`, `volumeHandle: authentik-authentik-stack-db-2`.
- Ostatnia migawka (`authentik-stack-db-weekly-20261207020000`): VolumeSnapshotContent ze sterownikiem
  `org.democratic-csi.nfs` i tym samym `volumeHandle`, `readyToUse: true`, `restoreSize: 218266624`.
- `restoreSize` wszystkich migawek od 2026-10-05 do 2026-12-07 jest **identyczny** (213151Ki), choć baza żyje i rośnie.
- Wniosek: sterownik NFS robi migawkę **zbioru danych NFS o tej samej nazwie**, który został po przeniesieniu bazy na
  iSCSI (PVC mają 74 dni), a nie zvola z żywą bazą. CloudNativePG raportuje backup jako `completed`, bo z jego punktu
  widzenia migawka powstała. Do potwierdzenia na hoście ZFS (sekcja 10). Dodatkowo w serii brakuje backupów
  2026-09-14, 2026-09-21 i 2026-09-28 (okres migracji).
- **Potwierdzone na hoście ZFS (`pve.home`, `zfs list -t all`, 2026-12-13):** wszystkie migawki serii
  `authentik-stack-db-weekly-*` leżą na starych zbiorach plikowych NFS (`rpool/k8s/authentik-authentik-stack-db-1`
  i `-2`, 107 MB i 71,3 MB, ostatnia zmiana danych w tym zbiorze: wrzesień), natomiast żywe woluminy bazy to zvole
  `rpool/k8s-iscsi/v/authentik-authentik-stack-db-1` (208 MB) i `-2` (189 MB), na których **nie ma ani jednej
  migawki**. Dodatkowo pierwsza migawka serii (2026-09-07, `restoreSize` 202731Ki) różni się od wszystkich
  późniejszych (213151Ki) — dokładnie jak przewidywał tani dowód poniżej. Hipoteza jest więc potwierdzona, nie
  tylko wysoce prawdopodobna.
- Dlaczego hipoteza była mocna: zbiór NFS i zvol o tej samej nazwie muszą leżeć w **różnych** zbiorach nadrzędnych
  (inaczej utworzenie zvola by się nie powiodło), a właśnie to pozwala sterownikowi NFS migawkować nieaktualny zbiór.
  Trzy niezależne wskaźniki są spójne: sterownik w klasie migawki, ten sam `volumeHandle` i stały `restoreSize`.
  Tani dodatkowy dowód: porównać `restoreSize` migawki z 2026-09-07 z późniejszymi — jeśli pierwsza się różni, a
  reszta jest identyczna, zamrożenie jest potwierdzone bez wchodzenia na hosta.
- Skutek dla tego planu: **cotygodniowe migawki nie są dziś backupem**. Krok 0 naprawia klasę; niezależnie od tego
  przed każdym krokiem robimy logiczny zrzut `pg_dump` — on jest podstawą rollbacku.

## 4. Rozważone warianty

1. **Nie aktualizować (zostać na 2026.5.x, ewentualnie 2026.5.6).** Najprostsze, zero ryzyka migracji. Wada: seria
   2026.5 przestaje dostawać poprawki bezpieczeństwa po wydaniu 2026.11 [niezweryfikowane: polityka wsparcia
   authentik — zwykle dwie ostatnie serie], a odkładanie zwiększa przyszły skok (2027.x wymusi przejście przez
   2026.8 i 2026.11 i tak). Odrzucone jako stan docelowy; akceptowalne jako pauza, jeśli krok 0 pokaże problemy.
2. **Jeden skok do 2026.11.0 (zmergowanie pull requestu Renovate).** Niewspierane przez upstream, a sam pull request
   nie zawiera `charts/authentik-2026.11.0.tgz` (helm-controller nie zbuduje chartu z niezgodnym `charts/`).
   Odrzucone.
3. **Dwa kroki z osobnymi pull requestami, logicznym zrzutem przed każdym i obserwacją między nimi.** Wybrane.
4. **Dwa kroki z blue/green (druga instancja authentik na kopii bazy).** Pozwala testować bez przerwy, ale wymaga
   drugiego Clustera CloudNativePG, drugiego Ingressu, osobnych sekretów i blueprintów — to złożoność bez wymogu,
   który by ją uzasadniał przy 164 MB bazy i jednym użytkowniku. Odrzucone (zasada „jeśli nie istnieje, nie może się
   zepsuć”).
5. **Dodatkowe zawężenie `listen.trusted_proxy_cidrs` do 10.244.0.0/16 (+127.0.0.0/8, ::1/128).** Utwardzenie, nie
   wymóg aktualizacji; zmiana dwóch rzeczy naraz utrudnia diagnozę. Odłożone jako opcja po kroku 2 (sekcja 9).

## 5. Procedura — przegląd

```d2
direction: right

krok0: "Krok 0\nnaprawa klasy migawek\n+ test backupu" {shape: rectangle}
krok1: "Krok 1\n2026.5.4 → 2026.8.7\n+ AUTHENTIK_WEB__BASE_URL" {shape: rectangle}
obserwacja: "Obserwacja\n≥ 48 godzin" {shape: oval}
krok2: "Krok 2\n2026.8.7 → 2026.11.0" {shape: rectangle}
koniec: "Sprzątanie\nreguła Renovate" {shape: rectangle}
odtworzenie: "Rollback:\nodtworzenie bazy z pg_dump\n+ revert pull requestu" {shape: hexagon; style.stroke: red}

krok0 -> krok1: "zrzut + migawka OK"
krok1 -> obserwacja: "weryfikacja 6.3 OK"
obserwacja -> krok2: "warunki 6.4 OK"
krok2 -> koniec: "weryfikacja 6.6 OK"
krok1 -> odtworzenie: "migracja nieudana\nlub krytyczna regresja" {style.stroke-dash: 3}
krok2 -> odtworzenie: "migracja nieudana\nlub krytyczna regresja" {style.stroke-dash: 3}
```

```d2
direction: right
przegladarka: Przeglądarka
lb: "MetalLB 10.1.200.1\n(externalTrafficPolicy: Cluster → SNAT)"
traefik: "traefik-internal\n(pod 10.244.x.y)"
svc: "Service authentik-stack-server\n(ClusterIP)"
server: "authentik server + embedded outpost\n(trusted_proxy_cidrs domyślnie 10.0.0.0/8)"
db: "CloudNativePG authentik-stack-db\n(PostgreSQL 18.4, iSCSI)"
app: "tekton / vmui / firecrawl"

przegladarka -> lb -> traefik
traefik -> svc: "Ingress authentik.dev.home\nX-Forwarded-For/Proto/Host"
traefik -> svc: "forwardAuth\n/outpost.goauthentik.io/auth/traefik"
svc -> server
server -> db
traefik -> app: "po 2xx z forwardAuth"
```

Zasada z poprzednich aktualizacji: **jeden pull request naraz**, następny dopiero po zielonej weryfikacji
poprzedniego. Każdy krok wymaga okna serwisowego (sekcja 12; decyzja właściciela zapisana w sekcji 13).

## 6. Procedura — szczegóły

### 6.0 Narzędzia, nazwy i wykonawcy

- `$TMPDIR` oznacza katalog tymczasowy użytkownika; zrzuty bazy trzymamy w katalogu domowym, poza repozytorium
  (jak w lipcu: `~/authentik-pre-…`), **nigdy nie commitujemy** (zawierają hasze haseł i sekrety); od razu
  `chmod 600` i druga kopia na innym nośniku lub hoście (zrzut to pojedynczy punkt awarii).
- **Wykonawcy:** kroki z gałęzi Git, `flux`, `kubectl get/describe/logs`, `helm` i weryfikacje — `@devops`.
  Zrzut i odtworzenie bazy robimy **bez przekierowań powłoki**, żeby `@devops` mógł je wykonać samodzielnie:
  `pg_dump --file` zapisuje plik w podzie, a `kubectl cp` kopiuje go na maszynę lokalną (odtworzenie: odwrotnie,
  `kubectl cp` do poda i `psql --file`). Zapisywalną ścieżkę w podzie CloudNativePG (`/tmp` lub `/controller/tmp`)
  trzeba potwierdzić przed krokiem 1 (`kubectl exec … -- sh -c` jest zabronione — użyć `kubectl exec … -- ls -ld /tmp`
  i próby `touch`); jeśli żadna ścieżka nie jest zapisywalna, zrzut z przekierowaniem (`>`) wykonuje człowiek albo
  `@general`. Plan nie zakłada milcząco, że ktoś „to zrobi” — wykonawca zrzutu i odtworzenia jest wskazany w
  warunku wstępnym każdego kroku.
- Zapisy do bazy (rollback, sekcja 7) tylko po wyraźnej zgodzie użytkownika w danej rozmowie.
- Role i hasła: zrzut `pg_dump` (w odróżnieniu od lipcowego `pg_dumpall`) **nie zawiera roli `authentik` ani
  hasła** — pochodzą z sekretu `authentik-stack-db-app` generowanego przez CloudNativePG i zostają nietknięte; nie
  odtwarzać ról ręcznie (kolizja `CREATE ROLE`). `pg_dump`/`psql` w podzie działają jako `postgres`
  (superużytkownik, gniazdo lokalne), dlatego `ALTER … OWNER TO authentik` w zrzucie ma sens.
- **Punkt odniesienia zbieramy raz, przed krokiem 0** (statusy blueprintów, liczba użytkowników, ostatnie
  migracje, `issuer`, dokładny ciąg `remote` z logu, restarty podów i instancji bazy) i używamy go w obu krokach; w
  ten sposób ewentualny restart bazy po zmianie klasy migawek (sekcja 10, punkt 8) nie zmąci porównań.
- Okno serwisowe nie może kolidować z harmonogramem: migawki ZFS 01:00, `ScheduledBackup` poniedziałki 02:00
  (`values.yaml`), 02:30 i nocny `vzdump` na Proxmoksie (Talos wyłączony z `vzdump`, ale host zajęty).
  Przed każdym krokiem `kubectl get scheduledbackup,backup --namespace authentik --context admin@k8s` — brak
  trwającego `Backup` i najbliższe zaplanowane uruchomienie po zakończeniu okna.

### 6.1 Krok 0 — naprawa kopii zapasowych (osobny pull request, przed krokiem 1)

Cel: żeby migawka CloudNativePG faktycznie zawierała bazę. Wymóg uzasadniający: rollback kroku 1 i 2 musi mieć
drugą, niezależną od zrzutu logicznego, kopię.

1. Potwierdzić diagnozę z 3.4 na hoście ZFS (sekcja 10, punkt 1).
2. Pull request `fix(authentik): snapshot class for iSCSI database volumes`:
   - `flux/infrastructure/authentik/chart/values.yaml`: `database.snapshotClassName: democratic-csi-iscsi`
     (z komentarzem: wolumeny `zfs-iscsi-db` wymagają klasy sterownika iSCSI; klasa NFS robi migawkę nieaktualnego
     zbioru NFS o tej samej nazwie i CloudNativePG mimo to raportuje `completed`).
   - Lokalnie: `yamllint .`, `uvx flux-local test --enable-helm --path flux/cluster --sources flux-system`.
3. Po mergu i rekoncyliacji: `kubectl get cluster.postgresql.cnpg.io authentik-stack-db --namespace authentik --context admin@k8s -o 'jsonpath={.spec.backup.volumeSnapshot.className}'`
   → `democratic-csi-iscsi`; pody bazy bez restartu [niezweryfikowane: czy zmiana sekcji `backup` nie restartuje
   instancji — sprawdzić `kubectl get pods --namespace authentik --context admin@k8s`].
4. Jednorazowy backup testowy (obiekt zdarzeniowy, świadomie nie w Git — to nie jest stan docelowy):

   ```yaml
   ---
   apiVersion: postgresql.cnpg.io/v1
   kind: Backup
   metadata:
     name: authentik-stack-db-test-iscsi
     namespace: authentik
   spec:
     cluster:
       name: authentik-stack-db
     method: volumeSnapshot
   ```

   `kubectl apply --filename <plik> --context admin@k8s`, potem
   `kubectl get backup.postgresql.cnpg.io authentik-stack-db-test-iscsi --namespace authentik --context admin@k8s`
   → `completed`, oraz
   `kubectl get volumesnapshot --namespace authentik --context admin@k8s` → nowa migawka z
   `SNAPSHOTCLASS democratic-csi-iscsi`, `READYTOUSE true`, `RESTORESIZE 2Gi` (zvol raportuje rozmiar wolumenu, jak
   przy `homebudget-db`).
5. **Test odtworzenia z migawki — wymagany (decyzja właściciela), warunek zamknięcia kroku 0.** Migawka w stanie
   `completed` nie dowodzi, że zawiera bazę — dowodem jest tylko odtworzenie (to dokładnie ten błąd, który diagnozuje
   3.4). Procedura: tymczasowy Cluster CloudNativePG (`bootstrap.recovery.volumeSnapshots` wskazujący migawkę z
   punktu 4) w osobnym namespace `authentik-restore-test`, `select count(*) from authentik_core_user` i porównanie z
   bazą produkcyjną; potem usunięcie całego namespace testowego (wyłącznie tego jednego, po jawnej zgodzie
   użytkownika). Wymaga osobnego krótkiego planu (`@devops`). Dodatkowo, tanio: `zfs list -t snapshot` dla zvola
   `authentik-authentik-stack-db-*` na `pve.home` (sekcja 10, punkt 1). Przypomnienie: podstawą rollbacku pozostaje
   zrzut logiczny; migawka iSCSI jest drugą, niezależną kopią.
   **Wykonane 2026-12-13:** klasa zmieniona (pull request w repozytorium głównym), pody bazy bez restartu (zmiana
   `spec.backup` nie restartuje instancji); backup testowy `authentik-stack-db-test-iscsi` `completed`,
   `RESTORESIZE 2Gi`, klasa `democratic-csi-iscsi`, migawka widoczna na hoście jako
   `rpool/k8s-iscsi/v/authentik-authentik-stack-db-2@snapshot-…` (189 MB). Test odtworzenia zrobiony w **tym samym**
   namespace `authentik` (Cluster `authentik-restore-test`, 1 instancja, `bootstrap.recovery.volumeSnapshots`), a nie w
   osobnym namespace, bo VolumeSnapshot musi leżeć w namespace nowego Clustera. Dane identyczne z produkcją
   (4 użytkowników, 37/37 blueprintów, 717 migracji, 164 MB, 5 aplikacji). Cluster testowy usunięty; pozostał po nim
   wolumen `pvc-27452390-…` w stanie `Released` (reclaim policy `Retain`) — do ręcznego sprzątnięcia. Ten sam błąd
   naprawiony dla bazy firecrawl (osobny pull request w repozytorium aplikacji; backup testowy
   `firecrawl-stack-db-test-iscsi` `completed`, `RESTORESIZE 1Gi`).
6. Pierwsza prawdziwa migawka z `ScheduledBackup` (poniedziałek 02:00) po zmianie klasy: `restoreSize` ma być
   równy rozmiarowi wolumenu (2Gi), nie 213151Ki — to dalszy sygnał, że klasa trafia do zvola; kontrola na bieżąco,
   nie blokuje kroku 1, jeśli test odtworzenia z punktu 5 przeszedł.
7. Stare, bezwartościowe migawki NFS (11 sztuk od 2026-09-07) — nie kasować w tym kroku; decyzja w sekcji 9.

### 6.2 Krok 1 — przygotowanie (dzień wykonania, przed mergem)

Warunki wstępne (wszystkie muszą być spełnione; polecenia tylko do odczytu):

```bash
flux get helmreleases --namespace authentik --context admin@k8s           # oba Ready
flux get kustomizations authentik authentik-blueprints --namespace flux-system --context admin@k8s
kubectl get cluster.postgresql.cnpg.io authentik-stack-db --namespace authentik --context admin@k8s   # healthy, 2/2
kubectl get pods --namespace authentik --context admin@k8s --output wide # brak CrashLoopBackOff
kubectl get deployment --namespace authentik --context admin@k8s --output wide   # obraz 2026.5.4
```

Kontrola bazy (odczyt; wynik zapisać w notatkach z wykonania):

```bash
kubectl exec authentik-stack-db-1 --namespace authentik --context admin@k8s -c postgres -- \
  psql --dbname authentik --command "select pg_is_in_recovery();" \
  --command "select name, status from authentik_blueprints_blueprintinstance where status <> 'successful';" \
  --command "select count(*) from authentik_core_user;" \
  --command "select app, name from django_migrations order by id desc limit 5;"
```

`pg_is_in_recovery` musi zwrócić `f` (to jest primary; jeśli nie, użyć poda wskazanego w kolumnie PRIMARY
`kubectl get cluster.postgresql.cnpg.io …`).

Backup (wykonawca wg 6.0; bez przekierowań, plik w podzie, potem `kubectl cp`). Nazwa zrzutu niesie wersję, **przed
którą** został zrobiony — `~/authentik-pre-2026.8.7-<data>.sql` dla kroku 1 i `~/authentik-pre-2026.11.0-<data>.sql`
dla kroku 2 (patrz sekcja 7):

```bash
kubectl exec authentik-stack-db-1 --namespace authentik --context admin@k8s -c postgres -- \
  pg_dump --dbname authentik --format plain --file /tmp/authentik-pre-2026.8.7-<data>.sql
kubectl cp authentik/authentik-stack-db-1:/tmp/authentik-pre-2026.8.7-<data>.sql ~/authentik-pre-2026.8.7-<data>.sql \
  --container postgres --context admin@k8s
chmod 600 ~/authentik-pre-2026.8.7-<data>.sql
tail -n 3 ~/authentik-pre-2026.8.7-<data>.sql           # musi zawierać "PostgreSQL database dump complete"
head -n 1 ~/authentik-pre-2026.8.7-<data>.sql           # musi zaczynać się od "-- PostgreSQL database dump"
ls -l ~/authentik-pre-2026.8.7-<data>.sql               # rząd wielkości 100–150 MB (lipiec: 117 MB, baza: 164 MB)
grep -c '^COPY ' ~/authentik-pre-2026.8.7-<data>.sql    # liczba tabel z danymi, porównać z kolejnym zrzutem
```

(`kubectl cp` wymaga `tar` w obrazie poda — [niezweryfikowane]; wariant awaryjny: człowiek wykonuje
`kubectl exec … -- pg_dump … > plik`.) Druga kopia pliku na innym nośniku lub hoście jest warunkiem wstępnym
merge’a. Po skopiowaniu usunąć plik z poda: `kubectl exec … -- rm /tmp/authentik-pre-2026.8.7-<data>.sql`.

Format `plain` jak w lipcu: łatwo zweryfikować bez lokalnego `pg_restore` i odtworzyć przez `psql`. Dodatkowo, po
kroku 0, backup migawkowy na żądanie (manifest jak w 6.1.4, nazwa `authentik-stack-db-pre-2026-8-7`) i sprawdzenie
`completed`.

Warunek wstępny dla migracji (I2): upewnić się, czy migracje authentika są serializowane. Przy `replicas: 2` serwera i
`maxSurge: 2` w jednej chwili powstają dwa nowe pody serwera, a `helm template` nie pokazuje hooków ani
kontenerów inicjalizujących. [Niezweryfikowane: czy migracje startują w entrypoincie/kontenerze inicjalizującym i
czy są chronione blokadą — sekcja 10, punkt 10.] Do czasu potwierdzenia, na czas każdego kroku ustawić w tym samym
pull requeście `authentik.server.replicas: 1` (po stabilnej weryfikacji przywrócić 2 osobnym małym pull requestem).

Pull request `feat(authentik): upgrade to 2026.8.7` (gałąź robocza, nie Renovate):

1. `flux/infrastructure/authentik/chart/Chart.yaml`: dependency `version: "2026.8.7"`, `appVersion: "2026.8.7"`.
2. W katalogu chartu: `helm dependency update` → nowy `Chart.lock`, `charts/authentik-2026.8.7.tgz`, usunięty
   `charts/authentik-2026.5.4.tgz`. Commit wszystkich trzech zmian (AGENTS.md, „Helm patterns”).
3. `values.yaml`, w bloku `authentik:` → `authentik:` (obok `log_level`):

   ```yaml
       # Base URL instancji. Od 2026.8 ustawienie systemowe, od 2026.11 wymagane do startu.
       # Zmienna AUTHENTIK_WEB__BASE_URL zasila je przy migracji; wartość musi być zgodna z
       # authentik_host embedded outpostu (blueprint-outpost.yaml) i z AUTHENTIK_HOST.
       web:
         base_url: https://authentik.dev.home
   ```

4. `release.yaml` `timeout: 15m` (konwencja AGENTS.md dla nietrywialnych HelmReleasów; długie migracje). Kustomization
   `authentik` zostaje bez zmian: przy `wait: true` po przekroczeniu `timeout: 10m` ponawia co minutę i zieleni się,
   gdy HelmRelease osiągnie gotowość (mniej zmian na raz). **Nie dodawać** `upgrade.remediation` ze strategią
   rollback.
5. `authentik.server.replicas: 1` na czas kroku (warunek wstępny dotyczący migracji powyżej).
6. `renovate.json`: reguła z sekcji 8 (jeżeli nie trafiła tam wcześniej osobnym pull requestem); jej poprawność
   sprawdzić lokalnie `npx --yes --package renovate renovate-config-validator renovate.json`, bo workflow `validate`
   uruchamia się tylko dla `flux/**` i nie wychwyci literówki.
7. Lokalnie: `yamllint .`; `uvx flux-local test --enable-helm --path flux/cluster --sources flux-system`; porównanie
   `helm template` starej i nowej wersji — oczekiwane różnice wyłącznie jak w 3.2 plus nowy klucz
   `AUTHENTIK_WEB__BASE_URL` w sekrecie `authentik-stack`.
8. Workflow `validate` zielony; merge; `flux reconcile kustomization flux-system --namespace flux-system --with-source --context admin@k8s`.

Kolejność zdarzeń po mergu: helm-controller aktualizuje Secret i Deploymenty; przy `maxSurge: 2` startują nowe pody
serwera i workera 2026.8.7 obok starych (z `replicas: 1` serwera — jeden nowy pod); proces uruchamiający migracje
robi je jednokrotnie [do potwierdzenia, 10.10]; stare pody 2026.5.4 mogą przez chwilę zgłaszać błędy na zmienionym
schemacie — oczekiwane; po gotowości nowych podów stare są usuwane. Embedded outpost w nowym serwerze łączy się z
API i ładuje providery.

### 6.2a Krok 1 — wykonanie 2026-12-13 (notatki z przebiegu)

- Zrzut `pg_dump` zapisany w podzie w `/controller/tmp` (`/tmp` jest tylko do odczytu; `/controller/tmp` jest
  zapisywalny, `tar` istnieje, `kubectl cp` działa), skopiowany do `~/authentik-pre-2026.8.7-2026-12-13.sql`
  (70751887 B, 215 tabel `COPY`) i na `pve.home` do `/rpool/home/backup/authentik-db-dumps/` (ten sam rozmiar).
  Nowszy `pg_dump` kończy plik liniami `\unrestrict …`, więc kontrola „koniec zrzutu” szuka znacznika
  `PostgreSQL database dump complete` w kilku ostatnich liniach, nie w ostatniej.
- Przed zmianą: migawka iSCSI `authentik-stack-db-pre-2026-8-7` (`completed`).
- Pull request z `Chart.yaml`, `Chart.lock`, `charts/authentik-2026.8.7.tgz`, `web.base_url`, `server.replicas: 1`,
  `timeout: 15m` HelmReleasu i regułą Renovate zmergowany; rollout ok. 2 minuty, bez interwencji.
- Migracje są serializowane: w logu serwera `lifecycle.migrate` zwalnia „database lock” po migracjach
  (sekcja 10, punkt 10 rozstrzygnięty); `server.replicas: 1` zostaje do zakończenia kroku 2 (nie przywracać 2
  między krokami — dwie zmiany tej samej wartości bez korzyści).
- Weryfikacja: obraz 2026.8.7 (serwer i worker), outpost `2026.8.7`, 777 migracji (było 717), `Backfilled base_url:
  https://authentik.dev.home`, `issuer` Grafany bez zmian, forwardAuth `tekton`/`vmui` → 302 do authentika,
  `remote` 10.244.2.0/.1 i `scheme` https jak w punkcie odniesienia.
- Obserwacja: trzy domyślne blueprinty w `error` od 01:15:25 UTC — `Default - Brand` (stary worker 2026.5.4 na już
  zmigrowanym schemacie: brak kolumny `prevent_duplicate_devices`; powinien się naprawić przy następnym
  przebiegu wykrywania), `System - Object Attributes - User` i `Default - Request flow` (brak plików
  `/blueprints/system/object-attributes-user.yaml` i `/blueprints/default/flow-default-request-flow.yaml` — w 2026.8
  usunięte/przeniesione; osierocone instancje). Nasze 37 blueprintów jest `successful`.
  **Korekta (po wykonaniu):** to nie były brakujące pliki ani osierocone instancje. Przyczyna wszystkich trzech: stary
  worker 2026.5.4 w trakcie rolloutu nadal podejmował zadania `apply_blueprint` dla nowej wersji i oznaczał domyślne
  blueprinty jako `error`. Same nie wracają do `successful`. **Naprawa:** po rolloucie ponowić je z **nowego** workera:
  `kubectl exec deploy/authentik-stack-worker --namespace authentik --context admin@k8s -- ak shell -c "from authentik.blueprints.models import BlueprintInstance; from authentik.blueprints.v1.tasks import apply_blueprint; [apply_blueprint.send_with_options(args=(i.pk,), rel_obj=i) for i in BlueprintInstance.objects.exclude(status='successful')]"`
  (polecenie drukuje długi log startowy — filtrować `tail`); po ponowieniu 40/40 `successful`. Ten sam objaw po
  każdej zmianie odtwarzającej worker (np. nowa ConfigMapa blueprintu): `Embedded Outpost Providers` chwilowo w
  `error`, naprawiane tym samym poleceniem.
- Po kroku 1 naprawione osobnymi pull requestami: `user.groups.all()` zamiast `ak_groups` w „Kubernetes Groups
  Mapping”, `grant_types` dla Grafany i Talosa (2.2a), kafelek Headlamp jako launcher.

### 6.3 Krok 1 — weryfikacja

Okno: HelmRelease `Ready` w ciągu 15 minut od rekoncyliacji; pełna weryfikacja w ciągu 30 minut.

```bash
flux get helmreleases --namespace authentik --context admin@k8s
kubectl get deployment --namespace authentik --context admin@k8s --output wide        # server 2/2, worker 1/1, obraz 2026.8.7
kubectl get pods --namespace authentik --context admin@k8s                              # brak restartów nowych podów
kubectl logs deployment/authentik-stack-worker --namespace authentik --context admin@k8s --since 30m | grep -i -E 'migrat|error|exception|base url'
kubectl logs deployment/authentik-stack-server --namespace authentik --context admin@k8s --since 30m | grep -i -E 'error|exception|panic|Loaded application'
```

Kryteria powodzenia:

1. Migracje zakończone (`django_migrations` ma nowe wpisy, brak błędów migracji w logach worker/server).
2. W logach serwera `Loaded application` dla `tekton.dev.home` i `vmui.dev.home`, user agent
   `goauthentik.io/outpost/2026.8.7` (wersja outpostu = wersja serwera).
3. Blueprinty: zapytanie `status <> 'successful'` z 6.2 zwraca zero wierszy — **po ponowieniu nieudanych z nowego
   workera** (6.2a: stary worker w trakcie rolloutu psuje domyślne blueprinty; to oczekiwane, nie regresja).
   Dla każdego providera OAuth2/OIDC sprawdzić, że `grant_types` jest jawne (2.2a). Uwaga na „Known wrinkle” z AGENTS.md:
   `blueprint-outpost.yaml` może chwilowo być w `error`, jeśli zostanie zastosowany przed blueprintami providerów —
   samo się naprawia przy następnym przebiegu wykrywania; nie poprawiać ręcznie w interfejsie. Diagnozować z poda
   **workera**: `kubectl exec deploy/authentik-stack-worker --namespace authentik --context admin@k8s -- ls /blueprints/mounted/`.
   Status inny niż `successful` po 30 minutach = problem do analizy.
4. OIDC: `curl -sk https://authentik.dev.home/application/o/grafana/.well-known/openid-configuration` → 200,
   `issuer` dokładnie `https://authentik.dev.home/application/o/grafana/` (jak przed aktualizacją). Ręcznie: logowanie
   do Grafany i do Headlampa przez authentik, wylogowanie; `kubectl` przez OIDC (provider „Talos Cluster”,
   przekierowanie `localhost:8000`), jeżeli jest używany.
5. forwardAuth: `curl -sk -o /dev/null -w '%{http_code} %{redirect_url}\n' https://tekton.dev.home/` i to samo dla
   `https://vmui.dev.home/` → `302` do `https://authentik.dev.home/…`; po zalogowaniu w przeglądarce dashboard Tekton
   i vmui otwierają się z nagłówkami użytkownika (brak pętli przekierowań).
6. Nagłówki zaufanego proxy: sygnałem głównym są `scheme` = `https`, poprawny `issuer` (punkt 4) i przekierowania
   forwardAuth (punkt 5) — przy ignorowaniu `X-Forwarded-*` pękają pierwsze. Pomocniczo: w logu serwera dla żądania
   przeglądarki do `authentik.dev.home` porównać pole `remote` **literalnie** z ciągiem zapisanym w punkcie
   odniesienia (przed krokiem 0); adres bramy węzła (10.244.N.0/10.244.N.1) i adres poda Traefika leżą w tej samej
   puli i łatwo je pomylić. Jeżeli `remote` pokazuje adres poda Traefika albo `scheme` = `http`, authentik ignoruje
   `X-Forwarded-*` — wtedy ustawić jawnie `listen.trusted_proxy_cidrs` (wariant 5 z sekcji 4) i zdiagnozować przed
   krokiem 2.
6a. Spójność adresów: `AUTHENTIK_HOST` w `global.env` (`values.yaml`), `authentik_host` w `blueprint-outpost.yaml` i
   `web.base_url` mają pozostać identyczne (`https://authentik.dev.home`) — przy przepisaniu outpostu na Rust to
   zależność warta nazwania, nie tylko obserwowania pośrednio.
7. Base URL: interfejs administracyjny → System → Settings: pole Base URL = `https://authentik.dev.home`. Jeżeli puste,
   ustawić ręcznie i odnotować (wtedy zmienna środowiskowa tylko podpowiada migracji — patrz sekcja 10, punkt 3).
8. E-mail odzyskiwania (flow „Recovery Flow”) — opcjonalnie, wysłanie testowego e-maila z interfejsu.

### 6.4 Między krokami — obserwacja i warunki kroku 2

Minimum 48 godzin na 2026.8.7 (decyzja w sekcji 13). Przed krokiem 2 wszystkie warunki:

1. Brak nowych restartów podów authentik i błędów `error`/`panic` w logach poza znanym szumem z 2.5.
2. Base URL ustawiony i niepusty (6.3, punkt 7).
3. Schematy `t_*`: nadal brak (zapytanie z 2.4); endpointy RAC: nadal 0.
4. Sprawdzić, czy wyszedł 2026.11.x (`index.yaml` repozytorium chartów); jeśli tak — celem kroku 2 jest najnowszy
   patch 2026.11.x, a ten dokument trzeba uzupełnić o jego różnice chartu (powtórzyć 3.2).
5. Potwierdzone pozycje z sekcji 10 oznaczone jako wymagane przed krokiem 2.
6. Nowy zrzut `pg_dump` (`~/authentik-pre-2026.11.0-2026-12-XX.sql`) + backup migawkowy na żądanie, zweryfikowane
   jak w 6.2.

### 6.5 Krok 2 — 2026.8.7 → 2026.11.0

Pull request `feat(authentik): upgrade to 2026.11.0`:

1. `Chart.yaml`: dependency i `appVersion` `2026.11.0`; `helm dependency update`; commit `Chart.lock`,
   `charts/authentik-2026.11.0.tgz`, usunięty `charts/authentik-2026.8.7.tgz`.
2. Bez zmian values (`web.base_url` zostaje; **nie** ustawiać `AUTHENTIK_TENANTS__ACKNOWLEDGE_REMOVAL` — nie ma czego
   potwierdzać, a ciche obejście bramki to łamanie zasady #10).
3. `renovate.json`: usunięcie reguły tymczasowej (sekcja 8) — może iść w tym samym pull requeście albo zaraz po nim.
4. Walidacja lokalna i CI jak w 6.2.

### 6.6 Krok 2 — weryfikacja

Te same polecenia i kryteria co w 6.3 (z wersją 2026.11.0), plus:

1. Serwer startuje bez komunikatu „No base URL is configured”.
2. W logach migracji brak zatrzymania na kontroli tenantów.
3. Blueprinty z policy bindings (`grafana`, `tekton`, `victoria-metrics`) w statusie `successful` — kontrola znanej
   regresji `target` w powiązaniach polityk.
4. Sekret `authentik-stack` zawiera nowe ścieżki GeoIP (zmiana oczekiwana, bez wpływu).

## 7. Rollback

Fakty:

- Migracje bazy authentik nie mają wspieranej ścieżki wstecz między wydaniami głównymi; starszy obraz na zmigrowanej
  bazie zwykle nie wystartuje lub zachowa się nieprzewidywalnie. **Rollback Helm / revert pull requestu bez
  odtworzenia bazy jest zabroniony**, dlatego HelmRelease nie może mieć `upgrade.remediation` z rollbackiem.
- Do chwili, gdy pierwszy nowy pod zacznie migracje, wystarczy revert pull requestu (np. obraz się nie pobrał,
  render chartu się nie powiódł — HelmRelease w błędzie, stare pody nadal działają dzięki `maxUnavailable: 0`).

Kiedy odtwarzać bazę: migracja zakończona błędem i nie da się jej dokończyć w rozsądnym czasie (np. 30 minut
diagnozy) albo po migracji występuje regresja krytyczna (brak logowania OIDC lub forwardAuth bez obejścia).
Problemy kosmetyczne lub jednej funkcji — naprawa w przód, nie rollback.

Procedura (wykonuje `@devops` lub `@general` — wykonawcę wskazuje warunek wstępny kroku, 6.0 — po wyraźnej zgodzie
użytkownika; ok. 20–30 minut niedostępności pojedynczego logowania i wszystkich usług za forwardAuth; utrata zmian od
chwili zrzutu: sesje, zdarzenia, zmiany w interfejsie).

**Który zrzut:** wyłącznie zrzut wykonany **bezpośrednio przed wycofywanym krokiem** — przy rollbacku kroku 1 plik
`~/authentik-pre-2026.8.7-<data>.sql`, przy rollbacku kroku 2 plik `~/authentik-pre-2026.11.0-<data>.sql`.
Pomyłka w którąkolwiek stronę jest groźna: zrzut sprzed kroku 1 przy cofaniu kroku 2 daje bazę w starym schemacie i
utratę tygodnia zmian z obserwacji; zrzut sprzed kroku 2 przy cofaniu do 2026.8.7 jest bazą *nowszą* niż obraz, czyli
stanem zabronionym powyżej. W poleceniach poniżej `<zrzut>` to ta jedna ścieżka; kolejność poleceń jest wiążąca.

Kolejność jest wiążąca także dla zamrożenia: Kustomization `authentik` ma `interval: 1m` i `prune: true`, więc samo
zawieszenie HelmReleasu nie wystarcza — dowolny nowy commit na `main` (np. zmergowany pull request Renovate)
uruchomiłby `helm upgrade` w trakcie odtwarzania. Na czas okna wstrzymać automatyczny merge pull requestów (Renovate
w tym repozytorium ma `automerge: false`, ale nie scalamy nic ręcznie).

```bash
# 1. Zamrożenie obu obiektów
flux suspend kustomization authentik --namespace flux-system --context admin@k8s
flux suspend helmrelease authentik-stack --namespace authentik --context admin@k8s
kubectl scale deployment authentik-stack-server authentik-stack-worker --replicas 0 --namespace authentik --context admin@k8s

# 2. Sprawdzenie zrzutu PRZED jakąkolwiek destrukcją (wszystkie cztery muszą przejść; inaczej STOP)
test -s <zrzut>
head -n 1 <zrzut>                                     # zaczyna się od "-- PostgreSQL database dump"
tail -n 3 <zrzut>                                     # zawiera "PostgreSQL database dump complete"
ls -l <zrzut>                                         # rząd wielkości 100–150 MB; porównać z notatką z kroku

# 3. Primary — sprawdzić kolumnę PRIMARY:
kubectl get cluster.postgresql.cnpg.io authentik-stack-db --namespace authentik --context admin@k8s

# 4. Zrzut do poda, kasowanie i odtworzenie jako jedna transakcja ("wszystko albo nic")
kubectl cp <zrzut> authentik/authentik-stack-db-1:/tmp/authentik-restore.sql --container postgres --context admin@k8s
kubectl exec authentik-stack-db-1 --namespace authentik --context admin@k8s -c postgres -- \
  psql --command "DROP DATABASE authentik WITH (FORCE);" --command "CREATE DATABASE authentik OWNER authentik;"
kubectl exec authentik-stack-db-1 --namespace authentik --context admin@k8s -c postgres -- \
  psql --dbname authentik --single-transaction --set ON_ERROR_STOP=1 --file /tmp/authentik-restore.sql
```

(Ścieżka z `kubectl cp` zależy od zapisywalnego katalogu poda, 6.0; wariant awaryjny: człowiek wykonuje
`kubectl exec --stdin … psql … < <zrzut>`.) Dzięki `--single-transaction` przerwane odtwarzanie zostawia **pustą**
bazę, którą można odtworzyć ponownie — nie bazę napoczętą. Przed krokiem 4 zrzut jest już sprawdzony (krok 2), a
migawki iSCSI (po kroku 0) są drugą drogą odtworzenia.

Następnie, w tej kolejności: revert pull requestu kroku w Git i push (dopiero teraz repozytorium wraca do starej
wersji); `flux resume kustomization authentik --namespace flux-system --context admin@k8s`;
`flux resume helmrelease authentik-stack --namespace authentik --context admin@k8s`; helm-controller przywraca
stary chart i — ponieważ digest chartu się zmienił po revercie — także liczbę replik z Gita (jeśli nie, przywrócić ją
jawnie: `kubectl scale … --replicas <wartość z values>`); weryfikacja jak w 6.3 dla starej wersji. Usunąć plik z poda
(`kubectl exec … -- rm /tmp/authentik-restore.sql`).

Alternatywa (gdy zrzut jest uszkodzony): odtworzenie z migawki iSCSI przez nowy Cluster CloudNativePG z
`bootstrap.recovery.volumeSnapshots` — wymaga zmiany nazwy Clustera albo usunięcia obecnego, a więc i sekretu
`authentik-stack-db-app`; to osobna, dłuższa procedura (ok. godziny) i powód, dla którego krok 0 jest warunkiem.

## 8. Renovate

Stan [zweryfikowane]: otwarty pull request Renovate „chore(deps): update helm release authentik to v2026.11.0”
(gałąź `renovate/authentik-2026.x`) zmienia tylko `Chart.yaml` (dependency) i `Chart.lock`; nie zmienia
`appVersion` ani `charts/*.tgz`. Po mergu helm-controller miałby `Chart.yaml` z 2026.11.0 i archiwum 2026.5.4 w
`charts/` — chart by się nie zbudował. Renovate (manager `helmv3`) aktualizuje `Chart.lock`, ale nie archiwa
podchartów.

Propozycja:

1. Zamknąć ten pull request z komentarzem: „Niewspierany skok z 2026.5 przez dwie serie i brak
   `charts/authentik-2026.11.0.tgz`. Aktualizacja idzie dwoma krokami według
   `docs/plans/2026-12-13-authentik-upgrade-design.md`.” Zamknięcie sprawia, że Renovate ignoruje tę konkretną wersję
   (2026.11.0), więc nie wróci z nią po zdjęciu reguły [niezweryfikowane dla tej wersji Renovate: dla aktualizacji
   „minor” zamknięcie ignoruje konkretną wersję].
2. Reguła tymczasowa w `renovate.json` (osobny mały pull request przed krokiem 1 albo razem z nim):

   ```json
   {
     "description": "Tymczasowo: authentik wymaga aktualizacji po kolei przez każde wydanie główne (2026.5 -> 2026.8 -> 2026.11). Usunąć po kroku 2 planu docs/plans/2026-12-13-authentik-upgrade-design.md.",
     "matchManagers": ["helmv3"],
     "matchDepNames": ["authentik"],
     "allowedVersions": "<2026.9.0"
   }
   ```

   Jeśli Renovate otworzy pull request 2026.8.7, zanim powstanie ręczny — można go użyć jako bazy (dopisać commit z
   archiwum, `appVersion` i values) albo zamknąć; nie mergować bez archiwum.
3. Po kroku 2 usunąć regułę. Kolejne skoki (2027.x) znowu trzeba robić seriami — dwie opcje (decyzja w sekcji 13;
   przyjęto (a)): (a) za każdym razem reguła tymczasowa jak wyżej; (b) reguła stała
   `"separateMultipleMinor": true` dla `authentik`, żeby każda seria dostawała osobny pull request, plus
   `"postUpdateOptions": ["helmUpdateSubChartArchives"]`, żeby Renovate sam commitował `charts/*.tgz`
   [niezweryfikowane: istnienie i działanie obu opcji w obecnej wersji Renovate]. Nawet z (b) krok wersji głównej
   authentik pozostaje operacją ręczną (zrzut bazy, weryfikacja).

## 9. Dług i sprawy odłożone (świadomie poza zakresem)

1. 11 migawek `authentik-stack-db-weekly-*` z klasy NFS — prawdopodobnie bezwartościowe; skasować dopiero po
   potwierdzeniu diagnozy i po pierwszym poprawnym backupie iSCSI (decyzja właściciela). Sprawdzić też, czy
   pozostały zbiór NFS `authentik-authentik-stack-db-*` na hoście ZFS jest jeszcze potrzebny.
2. **Ten sam błąd dotyczy `firecrawl-firecrawl-stack-db` (potwierdzone na hoście ZFS, 2026-12-13):** jego migawki
   leżą na `rpool/k8s/firecrawl-firecrawl-firecrawl-stack-db-1/-2` (zbiory NFS, 13,4 MB), a żywe woluminy to zvole
   `rpool/k8s-iscsi/v/firecrawl-firecrawl-firecrawl-stack-db-1/-2` (24,5 MB i 24 MB) bez żadnych migawek. Do naprawy tą
   samą zmianą klasy migawek (osobny pull request w repozytorium aplikacji). Poprawnie działają kopie
   `homebudget-db` i `homebudget-garage` (migawki bezpośrednio na zvolach iSCSI). Do sprawdzenia: `ibakery-db`
   (zbiory `rpool/k8s/ibakery-ibakery-db-1/-2` — nie ma jej zvola w `k8s-iscsi`, więc prawdopodobnie nadal NFS i
   wtedy kopie są poprawne).
3. Brak providera dla `firecrawl.dev.home` (404 z 2.5) — trzy kroki z AGENTS.md, częściowo w repozytorium
   `jabbas/flux-homeapps`.
4. Aplikacja `headlamp` bez providera (2.2) — usunąć blueprint aplikacji albo dać Headlampowi własnego providera.
5. Utrata adresu klienta przez `externalTrafficPolicy: Cluster` (2.3) — osobna decyzja sieciowa (Traefik, MetalLB).
6. Zawężenie `listen.trusted_proxy_cidrs` (wariant 5).

## 10. Niezweryfikowane — kto i czym sprawdzi

| # | Co | Kiedy potrzebne | Kto / narzędzie |
|---|---|---|---|
| 1 | ~~Czy migawki klasy NFS obejmują nieaktualny zbiór NFS~~ — **rozstrzygnięte 2026-12-13** (`zfs list -t all` na `pve.home`): tak, migawki leżą na zbiorach NFS, a zvole iSCSI nie mają żadnych migawek (sekcja 3.4) | – | – |
| 2 | Pełne notatki wydań 2026.8 i 2026.11 („Upgrading” / „Breaking changes”): kolejność wydań, trusted proxy, Base URL, tenanci, RAC, API, CLI | przed krokiem 1 (2026.8) i krokiem 2 (2026.11) | `@webresearcher` (docs.goauthentik.io, sekcja release notes) |
| 3 | Semantyka `AUTHENTIK_WEB__BASE_URL`: tylko zasila migrację czy nadpisuje ustawienie z interfejsu przy każdym starcie | przed krokiem 1 | `@webresearcher` (dokumentacja konfiguracji) albo `@coder` (kod migracji w tagu `version/2026.8.7` repozytorium goauthentik/authentik) |
| 4 | Oficjalna zgodność authentik 2026.8/2026.11 z PostgreSQL 18 | przed krokiem 1 | `@webresearcher` (strona wymagań instalacji) |
| 5 | Czy istnieje lub jest zapowiedziany 2026.11.1 z poprawką regresji `target` w powiązaniach polityk | przed krokiem 2 | `@webresearcher` (GitHub releases goauthentik/authentik) |
| 6 | ~~Czy `job-recovery-emails.yaml` wywołuje CLI authentik z hasłem w argumencie (zmiana w 2026.8)~~ — **rozstrzygnięte przy przeglądzie:** szablon (`templates/job-recovery-emails.yaml`) nie wywołuje CLI, używa `AUTHENTIK_BOOTSTRAP_TOKEN` i HTTP API (`/api/v3/core/users/…/recovery_email/`), więc zmiana nas nie dotyczy | – | – |
| 7 | Opcje Renovate `separateMultipleMinor`, `helmUpdateSubChartArchives`, zachowanie po zamknięciu pull requestu „minor” | przed decyzją z sekcji 8, punkt 3 | `@webresearcher` (docs.renovatebot.com) |
| 8 | Czy zmiana `spec.backup.volumeSnapshot.className` restartuje instancje CloudNativePG | przed krokiem 0 | `@webresearcher` (dokumentacja CloudNativePG 1.31) lub obserwacja w oknie serwisowym |
| 9 | Pula `podSubnets` w konfiguracji Talos (zakładane 10.244.0.0/16) | tylko jeśli wybrany zostanie wariant 5 | odczyt `bootstrap/patch/` / konfiguracji wygenerowanej |
| 11 | ~~Kiedy `User.ak_groups` zostanie usunięte i czy `user.groups` ma to samo znaczenie~~ — **rozstrzygnięte w badaniu 2026-12-13 (źródło: Websearch, bez pełnych tagów)**: ostrzeżenie dodano w 2026.2 (PR „rbac: clean up roles and permissions”); `ak_groups` jest teraz tylko `@property` zwracającą `self.groups` z komentarzem „remove this after 2026”; pole `ak_groups` zostało przemianowane na `groups` (ta sama relacja M2M, bezpośrednie członkostwo), więc `user.groups.all()` daje wynik identyczny z `user.ak_groups.all()`; w 2026.8.x działa i tylko ostrzega (zewnętrzny raport na 2026.8.3); release notes 2026.8 i 2026.11 nie wspominają o usunięciu. **Niezweryfikowane:** czy `ak_groups` istnieje w tagu 2026.11.0 (kod `models.py` w tagach nie został odczytany) | przed krokiem 1: zmiana `user.ak_groups` → `user.groups` w `blueprint-talos-oidc.yaml` (zachowanie bez zmian, ostrzeżenie znika) | `@coder` (kod w tagach `version/2026.8.7` i `2026.11.0`), jeśli chcemy pewności co do 2026.11.0 |
| 10 | Czy migracje bazy authentik startują w entrypoincie lub kontenerze inicjalizującym serwera/workera i czy są serializowane (blokada doradcza PostgreSQL), a nie uruchamiane równolegle przez kilka podów; czy `kubectl cp` działa z obrazem poda CloudNativePG (`tar`) i która ścieżka jest zapisywalna | przed krokiem 1 | `@coder` (szablony chartu `templates/server`, `templates/worker`, kod migracji w tagu `version/2026.8.7`) i `@devops` (próba w podzie) |

## 11. Ryzyka

| Ryzyko | Ocena | Ograniczenie |
|---|---|---|
| Cotygodniowe migawki nie zawierają żywej bazy (istniejący problem) | **wysokie** | krok 0; zrzut `pg_dump` przed każdym krokiem jako podstawa rollbacku |
| Migracja bazy kończy się błędem w połowie | średnie | zrzut + procedura z sekcji 7; HelmRelease bez automatycznego rollbacku |
| Regresja przepisanego na Rust serwera / embedded outpostu (forwardAuth, sesje, nagłówki) | średnie | weryfikacja 6.3 punkty 2, 5, 6; obserwacja ≥ 48 godzin przed krokiem 2 |
| Chwilowe błędy starych podów 2026.5.4 na zmigrowanym schemacie podczas RollingUpdate | niskie–średnie | krótkie okno; zaakceptować w oknie serwisowym |
| Brak Base URL blokuje start 2026.11 | niskie | jawne `AUTHENTIK_WEB__BASE_URL` w kroku 1 + kontrola w interfejsie przed krokiem 2 |
| authentik przestaje ufać `X-Forwarded-*` od Traefika | niskie | domyślne CIDR obejmują 10.0.0.0/8 (zweryfikowane); kryterium 6.3 punkt 6 |
| Regresja zapisu `target` w powiązaniach polityk (2026.11.0) | niskie | dotyczy interfejsu/API; kontrola blueprintów; ewentualnie czekać na 2026.11.1 |
| Niezgodność z PostgreSQL 18.4 | niskie | 2026.5.4 działa na 18.4; potwierdzić (sekcja 10, punkt 4) |
| Kustomization `authentik` (`timeout: 10m`) kończy się przed HelmReleasem przy długich migracjach | niskie | ponawia co minutę i zieleni się po gotowości HelmReleasu; podnosimy tylko `timeout` HelmReleasu do 15 minut |
| Równoległe migracje przy dwóch nowych podach serwera (`replicas: 2`, `maxSurge: 2`) | średnie | `server.replicas: 1` na czas kroku; potwierdzenie mechanizmu (sekcja 10, punkt 10) |
| Rollback ze zrzutu o niewłaściwej wersji lub z napoczętą bazą | **wysokie** | zrzut nazwany wersją, sprawdzenie pliku przed `DROP`, `--single-transaction`, zamrożenie Kustomization i HelmReleasu (sekcja 7) |
| Okno kolidujące z zaplanowanymi migawkami lub kopią Proxmox | niskie | kontrola harmonogramu w 6.0 przed każdym krokiem |
| Kaskada `dependsOn` (`victoria-metrics`, `grafana`) czeka na `authentik` | niskie | oczekiwane; Grafana i vmui niedostępne do zakończenia kroku |

## 12. Pytania do właściciela (odpowiedzi: sekcja 13)

1. Okno serwisowe: podczas każdego kroku pojedyncze logowanie (Grafana, Headlamp, `kubectl` przez OIDC) i usługi za
   forwardAuth (Tekton, vmui) mogą być niedostępne przez kilka minut, a w razie rollbacku 20–30 minut. Kiedy?
2. Czy ręczne kroki są akceptowalne: zrzut `pg_dump` z przekierowaniem do pliku w katalogu domowym, kontrola Base
   URL w interfejsie (System → Settings), ewentualny rollback z `DROP DATABASE`?
3. Krok 0 jako osobny, wcześniejszy pull request — zgoda? I czy zrobić test odtworzenia z migawki (6.1.5)?
4. Czas obserwacji między krokami: 48 godzin czy tydzień? Czy na krok 2 czekać na 2026.11.1 (regresja powiązań
   polityk)?
5. Renovate po kroku 2: reguła tymczasowa przy każdej serii (a) czy reguła stała `separateMultipleMinor` +
   `helmUpdateSubChartArchives` (b)?
6. Czy przy okazji kroku 1 wyrównać `timeout` HelmReleasu i Kustomization `authentik` do 15 minut, czy zostawić
   wyłącznie zmianę wersji i Base URL?

## 13. Decyzje właściciela i zmiany po przeglądzie

Odpowiedzi właściciela na pytania z sekcji 12 oraz uwagi niezależnego recenzenta (uwzględnione w tym dokumencie):

| Pytanie | Decyzja |
|---|---|
| Poprawki z przeglądu (rollback, zamrożenie, migracje, test odtworzenia, wykonawca, harmonogram) | Przyjęte — wprowadzone w 6.0–6.3 i 7 |
| 1. Okno serwisowe | Potwierdzone przez właściciela; konkretny termin ustala właściciel przed każdym krokiem |
| 2. Ręczne kroki (zrzut, kontrola Base URL w interfejsie, ewentualny rollback z `DROP DATABASE`) | Zaakceptowane; zapisy do bazy tylko po zgodzie w danej rozmowie |
| 3. Krok 0 jako osobny wcześniejszy pull request i test odtworzenia z migawki | Tak — test odtworzenia jest warunkiem zamknięcia kroku 0 (6.1, punkt 5) |
| 4. Czas obserwacji; czekanie na 2026.11.1 | **Do potwierdzenia przez właściciela** — odpowiedź „tak” nie rozstrzygała wyboru. Przyjęte robocze: minimum 48 godzin na 2026.8.7; jeśli w tym czasie wyjdzie 2026.11.1, celem kroku 2 jest on |
| 5. Reguła Renovate | Robocze: (a) reguła tymczasowa, usuwana po kroku 2 (nie była w odpowiedziach właściciela) |
| 6. `timeout` | Robocze: tylko HelmRelease `authentik-stack` na 15 minut; Kustomization bez zmian (rada recenzenta) |

Zmiany względem wersji sprzed przeglądu: rollback — sprawdzenie zrzutu przed `DROP`, `--single-transaction`, zrzut
nazwany wersją, zamrożenie Kustomization i HelmReleasu; migracje — `server.replicas: 1` na czas kroku; wykonawca
zrzutu — bez przekierowań (`pg_dump --file` + `kubectl cp`); harmonogram migawek i kopii; punkt odniesienia przed
krokiem 0; `AUTHENTIK_HOST`/`base_url` jako warunek spójności; kryterium nagłówków proxy porównywane literalnie;
pozycja o `job-recovery-emails.yaml` zamknięta.
