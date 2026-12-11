# Aktualizacja siedmiu chartów Helm — plan (design)

Data: 2026-12-05. Status: propozycja, do akceptacji właściciela.
Zakres: Headlamp, Descheduler, metrics-server, CloudNativePG, MetalLB, Tekton Operator, Reflector.
Klaster: Talos 1.14.0, Kubernetes 1.37.0, kontekst `admin@k8s`.

## 1. Kontekst

Wszystkie HelmReleasy mają przypięte dokładne wersje chartów. Renovate miał otwierać pull requesty
z aktualizacjami, ale **od lipca 2026 nie otworzył ani jednego** — w `jabbas/flux-home-system`
i `jabbas/flux-homeapps` nie ma otwartych pull requestów (`gh pr list --state open` zwraca pusto),
ostatnie pull requesty Renovate zostały zmergowane 2026-07-07, a w repozytorium nie ma żadnego issue
(także „Dependency Dashboard”). Gałęzie zdalne to tylko `main` oraz dwie stare `test/*`. Każda z
siedmiu aktualizacji poniżej zostanie więc wykonana ręcznie, a przyczyna milczenia Renovate jest
osobnym, otwartym pytaniem (sekcja 9).

Lekcja z lipca 2026 (pamięć projektu): zmergowanie 14 pull requestów naraz zakończyło się
`context deadline exceeded` na trzech HelmReleasach. **Zasada tego planu: jeden pull request
naraz, następny dopiero po zielonej weryfikacji poprzedniego.**

### Stan wyjściowy (odczytany z klastra 2026-12-05)

| Komponent | HelmRelease (namespace) | Chart teraz → cel | Aplikacja teraz → cel | Plik i linia pinu |
|---|---|---|---|---|
| Headlamp | `headlamp` (`internal-apps`) | 0.43.0 → 0.46.0 | 0.43.0 → 0.46.0 | **repozytorium `jabbas/flux-homeapps`**: `internal-apps/headlamp.yaml`, linia 25 |
| Descheduler | `descheduler` (`kube-system`) | 0.36.0 → 0.37.0 | 0.36.0 → 0.37.0 | `flux/infrastructure/descheduler/release.yaml`, linia 12 |
| metrics-server | `metrics-server` (`kube-system`) | 3.13.1 → 3.14.0 | 0.8.1 → 0.9.0 | `flux/infrastructure/metrics-server/release.yaml`, linia 11 |
| CloudNativePG | `cloudnativepg-operator` (`cloudnativepg-system`) | 0.29.0 → 0.29.2 | operator 1.30.0 → 1.30.2 | `flux/infrastructure/cloudnativepg/release.yaml`, linia 11 |
| MetalLB | `metallb` (`metallb-system`) | 0.16.1 → 0.16.2 | 0.16.1 → 0.16.2; frr-k8s 0.0.25 → 0.0.27; FRR 10.4.3 → 10.6.2 | `flux/infrastructure/metallb/release/release.yaml`, linia 34 |
| Tekton Operator | `tekton-operator` (`tekton-operator`) | 0.81.1 → 0.82.1 | operator 0.81.1 → 0.82.1; Pipelines 1.15.0 → 1.18.x (niezweryfikowane dokładnie) | `flux/infrastructure/tekton/release/release.yaml`, linia 22 |
| Reflector | `reflector` (`kube-system`) | 10.0.57 → 10.0.81 | 10.0.57 → 10.0.81 | `flux/infrastructure/reflector/release.yaml`, linia 11 |

**Headlamp — gdzie dokładnie leży pin.** Ten repozytorium tylko wpina źródło: `flux/cluster/internal-apps.yaml`
definiuje GitRepository `home-applications` (`ssh://git@github.com/jabbas/flux-homeapps.git`, gałąź `main`)
i Kustomization `internal-apps` (`path: ./internal-apps`, `dependsOn: traefik, authentik`).
HelmRepository `headlamp` (namespace `internal-apps`, URL `https://kubernetes-sigs.github.io/headlamp/`)
**oraz** HelmRelease z pinem leżą w jednym pliku `internal-apps/headlamp.yaml` w `jabbas/flux-homeapps`
(HelmRepository linie 1–9, pin `version: "0.43.0"` w linii 25). Komentarz w liniach 21–24 („Pinned to 0.39.0 …
session-ttl”) jest nieaktualny od dawna — do usunięcia w tym samym pull requeście.
Uwaga: walidacja CI (`.github/workflows/validate.yaml`, `--sources flux-system`) **nie renderuje**
`flux-homeapps`, a samo `flux-homeapps` nie ma żadnego workflow — Headlamp nie ma bramki CI.

Klastry PostgreSQL zarządzane przez CloudNativePG (wszystkie po 2 instancje, wszystkie zdrowe):

| Cluster | Namespace | Primary | Obraz | `primaryUpdateMethod` | Kopie zapasowe |
|---|---|---|---|---|---|
| `authentik-stack-db` | `authentik` | `-1` | `postgresql:18.4-system-trixie` | `restart` | migawka wolumenu co tydzień (poniedziałek 02:00) |
| `firecrawl-firecrawl-stack-db` | `firecrawl` | `-2` | `postgresql:18.4-system-trixie` | `restart` | migawka wolumenu co tydzień (poniedziałek 02:30) |
| `homebudget-db` | `homebudget` | `-1` | `postgresql:18.7-minimal-trixie` (digest) | `switchover` | migawka wolumenu codziennie (01:00), klasa `democratic-csi-iscsi` |

Wszystkie mają `primaryUpdateStrategy: unsupervised`. ConfigMap operatora
`cnpg-controller-manager-config` jest pusty — **aktualizacje instance managera „w miejscu” są wyłączone**.

## 2. Metoda analizy i co pozostało niezweryfikowane

Zrobione dla każdego chartu: `helm show chart` (kubeVersion, appVersion, zależności),
`diff` wyników `helm show values` stary/nowy oraz `diff` wyników `helm template` stary/nowy
(dla Tekton i Headlamp z wartościami jak w repozytorium). Release notes z oficjalnych stron
(wyszukiwarka). Context7 nie był potrzebny.

Niezweryfikowane (do sprawdzenia przez wykonawcę przed mergem danego pull requesta):

1. **Tekton Operator 0.82.1** — nie udało się odczytać pełnych release notes 0.82.0/0.82.1 ani dokładnych
   wersji komponentów (Pipelines, Triggers, Dashboard, Pruner). `releases.md` operatora mówi
   „Pipeline: v1.18.x” dla 0.82. W zakładce Issues upstreamu widnieje zgłoszenie
   „Tekton Operator v0.82.0 installs a crashlooping SharedResource webhook” — treści nie odczytano;
   SharedResource jest komponentem wyłącznie OpenShift, więc prawdopodobnie nas nie dotyczy, ale trzeba to
   potwierdzić i sprawdzić, czy 0.82.1 je naprawia.
2. **Reflector 10.0.58 → 10.0.81** — 24 automatyczne wydania; te, które odczytano, to wyłącznie podbicia
   zależności (dependabot). Chart renderuje się identycznie poza tagiem obrazu.
3. **Headlamp 0.44 / 0.45** — przeczytano tylko notatki 0.46.0 (bez zmian łamiących dla trybu in-cluster;
   poprawki logowania/wylogowania OIDC).
4. **metrics-server** — macierz zgodności dla Kubernetes 1.37 nie jest jawnie opublikowana (0.9.0 jest budowany
   na bibliotekach Kubernetes 1.36.2; to samo dotyczyło 0.8.1, który działa dziś na 1.37).

## 3. Analiza per komponent

### 3.1 metrics-server 3.13.1 → 3.14.0 (ryzyko: niskie)

- Aplikacja 0.9.0: poprawka gotowości (readiness wymaga metryk węzłów i podów), cichsze logi przy
  niegotowych węzłach, łatki bezpieczeństwa Go. Flagi bez zmian — `--kubelet-insecure-tls=true` działa dalej.
- Values: tylko dodane `namespaceOverride` i `hostUsers`. Nasze values (`args`, `resources`) bez zmian.
- Render: jedyna zmiana to obraz `v0.8.1 → v0.9.0` i etykiety. Zmiana nazwy ClusterRole z changeloga
  (`fullname` zamiast `name`) **nie zmienia** nazwy przy nazwie release'u `metrics-server` — potwierdzone diffem.
- Brak CustomResourceDefinition. Kubernetes: OK.
- Uwaga: upstream wydał już obraz 0.9.1 (łatka CA bundle); chart 3.14.0 go nie zawiera — nie nadpisujemy
  tagu obrazu (jedna oczywista droga: wersja z chartu).

### 3.2 Descheduler 0.36.0 → 0.37.0 (ryzyko: niskie)

- 0.37 jest wydaniem dopasowanym do Kubernetes 1.37 — obecne 0.36 jest de facto o jedną wersję w tyle.
- Values: dodane `revisionHistoryLimit`, `podDisruptionBudget` (domyślnie wyłączony), `schedulerName`,
  `runtimeClassName`, `hostUsers`. Nic usuniętego.
- Render: ClusterRole traci czasownik `delete` na `pods` (zostaje `pods/eviction: create`) — zgodne
  z działaniem przez Eviction API, nie wpływa na naszą politykę.
- Nasza polityka używa przestarzałych (deprecated, nadal obsługiwanych na gałęzi głównej) argumentów
  `DefaultEvictor`: `evictSystemCriticalPods: false`, `evictLocalStoragePods: false`. Obie wartości są
  równe domyślnym ochronom `podProtections`, więc **można je po prostu usunąć** (odjąć, nie migrować).
  Rekomendacja: w tym samym pull requeście usunąć te dwie linie (zachowanie bez zmian), zostawić `nodeFit: true`.
- Brak CustomResourceDefinition. Brak zależnych Kustomizacji.

### 3.3 Reflector 10.0.57 → 10.0.81 (ryzyko: niskie, ale szeroki zasięg)

- Values bez zmian; render różni się wyłącznie tagiem obrazu i etykietami.
- Reflector jest w `dependsOn` dla `authentik`, `victoria-metrics` i `shared-secrets`. Restart kontrolera
  nie usuwa istniejących kopii sekretów (są zwykłymi obiektami Secret); ryzyko polega tylko na tym, że nowa
  wersja przestanie synchronizować zmiany. Dlatego osobny pull request i jawny test propagacji.
- Kustomization `reflector` ma `timeout: 2m` i `wait: true`; jeśli upgrade potrwa dłużej (pobieranie obrazu
  ~95 MB), zależne Kustomizacje przejściowo poczekają — to normalne.

### 3.4 Headlamp 0.43.0 → 0.46.0 (ryzyko: niskie)

- Values: wyłącznie dodane klucze (`oidc.autoLogin: false`, `staticPlugins.enabled: true`,
  `nodeShellNamespace`, `clusterProfile.namespaces`, `service.appProtocol`). Render z naszymi values różni
  się tylko obrazem `v0.43.0 → v0.46.0`.
- `staticPlugins.enabled: true` to dotychczasowe zachowanie (wbudowana wtyczka Prometheus) — bez zmian.
- Init container `ghcr.io/headlamp-k8s/headlamp-plugin-flux:latest` z `imagePullPolicy: Always` jest
  nieprzypięty — poza zakresem, ale odnotowane jako dług (patrz sekcja 8).

### 3.5 MetalLB 0.16.1 → 0.16.2 (ryzyko: średnie)

- Values: dodane `revisionHistoryLimit`, `speaker.gratuitousARPInterval`, `frr.tiniPath`,
  `frr.dockerStartPath`, `frr.securityContext` (domyślnie identyczny jak dotychczasowy zahardkodowany),
  `frrk8s.secretPassthrough`. Nasze values (`resources`) bez zmian.
- CustomResourceDefinitions: tylko pola dodane (m.in. `L2Advertisement.preferredNodeSelectors`,
  `asPathPrepend`, EVPN w frr-k8s). Nic usuniętego.
- Render: frr-k8s 0.0.25 → 0.0.27, **FRR 10.4.3 → 10.6.2**, nowa flaga `--health-probe-port=17472`,
  `defaultMode` sekretu memberlist 256 → 292. Używamy wyłącznie trybu L2 (`IPAddressPool` `10.1.200.0/24`
  + `L2Advertisement`), więc skok FRR nie ma wpływu funkcjonalnego, ale demonset frr-k8s się przetoczy.
- **Najważniejsze z release notes:** poprawiono wyprowadzanie klucza szyfrowania memberlist —
  *„speakery nie mogą wymieniać gossip przez granicę wersji, dopóki trwa rollout”*. W trybie L2 memberlist
  służy do szybkiego wykrywania awarii węzła; w trakcie rolloutu demonsetu speakerów (3 węzły) możliwe jest
  krótkie przełączenie węzła ogłaszającego adres i ponowne ARP. Spodziewana krótka przerwa
  (sekundy) dla usług LoadBalancer — w tym obu Traefików, czyli całego ruchu do `*.dev.home`.
- Znane zgłoszenie upstream (metallb/metallb#3184): na klastrze **jednowęzłowym** nowy pod
  `frr-k8s-statuscleaner` (hostNetwork, port 19443) nie może się zaplanować obok starego. U nas są 3 węzły,
  stary pod stoi na `talos3`, więc nowy zmieści się na `talos1`/`talos2` — nie dotyczy, ale to pierwsza
  rzecz do sprawdzenia, jeśli upgrade utknie.
- HelmRelease ma `interval: 24h` i domyślny timeout 5 minut, bez remediacji. Zmiana specyfikacji wymusza
  natychmiastową rekoncyliację, więc 24h nie opóźnia wdrożenia.

### 3.6 CloudNativePG chart 0.29.0 → 0.29.2, operator 1.30.0 → 1.30.2 (ryzyko: średnie)

- Values: dodane `additionalVolumes`, `additionalVolumeMounts`, `scratchData.emptyDir`,
  `monitoring.podMonitorScheme`, `monitoring.podMonitorTLSConfig`. Nasze values (`resources`) bez zmian.
- Render: obraz operatora 1.30.0 → 1.30.2, ClusterRole dostaje `delete` na `leases` (wymagane przez 1.30.2 —
  chart to załatwia), CustomResourceDefinitions tylko z dodanymi polami (`sseCustomerKey`,
  `s3AddressingStyle`, `restoreAdditionalCommandArgs`, kompresja `zstd`, nowe pola PodSpec z Kubernetes 1.37).
- Release notes 1.30.1 + 1.30.2: poprawki failover/switchover oparte o Lease primary, PgBouncer 1.26.1
  (nie używamy Poolerów), koniec wsparcia PostgreSQL 14 (mamy 18), domyślny obraz 18.7 **tylko dla klastrów
  bez `imageName`** — wszystkie nasze mają `imageName`, więc obraz PostgreSQL się nie zmieni. 1.30.1
  przestał cache'ować sekrety release'ów Helm w operatorze (mniejsze zużycie pamięci — nasz limit to 256Mi).
- Kubernetes: chart `kubeVersion >=1.29`; 1.30.x oficjalnie testowany do 1.36. Na 1.37 już działa 1.30.0,
  więc patch nie pogarsza sytuacji.
- **Wpływ na instancje (kluczowe):** przy wyłączonych aktualizacjach „w miejscu” zmiana obrazu operatora
  powoduje **rolling update wszystkich 6 podów instancji** (instance manager jest wstrzykiwany z obrazu
  operatora przez init container `bootstrap-controller`). Dla każdego klastra: najpierw replika, potem primary:
  - `authentik-stack-db` i `firecrawl-firecrawl-stack-db` (`primaryUpdateMethod: restart`): primary jest
    restartowany w miejscu — **krótka niedostępność zapisu/odczytu** (zwykle kilkadziesiąt sekund). Dla
    authentik oznacza to chwilową niedostępność SSO i wszystkich usług za forwardAuth.
  - `homebudget-db` (`switchover`): przełączenie na replikę, przerwa rzędu sekund.
  Gdyby wyłączyć ten efekt (`ENABLE_INSTANCE_MANAGER_INPLACE_UPDATES=true` w konfiguracji operatora),
  dochodzi nowy element konfiguracji tylko po to, by uniknąć jednorazowego restartu — **odrzucone**
  (zasada „czego nie ma, nie może się zepsuć”); akceptujemy krótką przerwę w oknie serwisowym.
- Kustomization `cloudnativepg` ma healthCheck na Deployment operatora i jest w `dependsOn` `authentik`.

### 3.7 Tekton Operator 0.81.1 → 0.82.1 (ryzyko: wysokie)

Ryzyko wysokie nie dlatego, że coś na pewno się zepsuje, tylko dlatego, że jest tu najwięcej ruchomych części,
najmniej zweryfikowanych notatek i najtrudniejszy rollback.

- Values: `controllers` zmienia domyślną wartość z jawnej listy na `""` (domyślna lista dla wariantu).
  Nie ustawiamy `controllers`, więc **nie trafiamy** w nową walidację chartu, która wywala render przy
  niewłaściwej liście (problem dotyczy tylko `--reuse-values`, którego Flux nie używa). Dodane: `registry`,
  `kubernetesMinVersion: "v1.34.0"` (nasz 1.37 spełnia). `operator.autoInstallComponents` i
  `defaultTargetNamespace` działają jak dotąd (env są w kontenerze `tekton-operator-lifecycle`;
  z kontenera `cluster-operations` usunięto ich duplikat — potwierdzone w szablonie).
- Render (z naszymi values):
  - Lista kontrolerów rośnie o `tektonkueue`, `tektonmulticlusterproxyaae`, `shipwrightbuild`. Komponenty te
    instalują się tylko po włączeniu w TektonConfig (scheduler domyślnie `disabled: true`, multi-cluster
    domyślnie wyłączony, Shipwright `enabled: false`). **Do weryfikacji po wdrożeniu:** brak nowych
    Deploymentów w `tekton-pipelines`.
  - Nowe CustomResourceDefinitions (m.in. ShipwrightBuild) — wyłącznie dodane.
  - RBAC: `tekton-config-read-role` → zmiana nazwy na `tekton-operator-config-read-role` (Helm usunie starą,
    utworzy nową); nowe `tekton-operator-scheduler-role`, `tekton-operator-pac-controller-role` oraz
    `tekton-operator-result-read-role` związany z grupą `system:authenticated` (każdy uwierzytelniony
    użytkownik może czytać obiekty `TektonResult`; nie mamy żadnego — akceptowalne, odnotowane).
  - Nowe nazwy leader election (`CONFIG_LEADERELECTION_NAME`) dla operatora i webhooka.
- Komponenty: operator przetoczy Pipelines z 1.15.0 do linii 1.18.x oraz Triggers/Dashboard/Pruner do nowszych
  wersji. Pipelines 1.18.0: nowa opcja `onError: continueAndFail`; **etykiety zarządzane przez kontroler
  (`tekton.dev/pipeline`, `tekton.dev/pipelineTask`, `tekton.dev/pipelineRun`) stają się niezmienne** — nasze
  zasoby w `flux/infrastructure/tekton/ci/` ich nie modyfikują (sprawdzone grep-em). Zmiany 1.16–1.17
  niezweryfikowane szczegółowo.
- `flux/infrastructure/tekton/config/config.yaml`: obejście paniki walidatora PipelinesAsCode (blok
  `settings`) **zostaje** — nawet jeśli 0.82 to naprawia (zgłoszenie upstream tektoncd/operator#4057), dotyczy
  tylko świeżego CREATE i jest semantycznie no-op. Komentarze w tym pliku wymieniają „0.81.1” — po upgrade do
  zaktualizowania w kolejnej zmianie dokumentacyjnej.
- **Pętla rolloutu `el-github` (AGENTS.md):** Triggers propagują etykiety do szablonu poda EventListenera.
  Bazowa rewizja Deploymentu `ci/el-github` dziś: **2330**. Po upgradzie spodziewamy się +1/+2 (nowy obraz
  sinka), potem stabilizacji. Dalszy wzrost = regresja pętli.
- Alternatywa rozważona: 0.81.2 (patch na obecnej linii, bez skoku Pipelines). Prostsza i bezpieczniejsza, ale
  odkłada problem — linia 0.81 kończy wsparcie 2027-08-10, 0.82 dopiero 2027-11-16. Rekomendacja: 0.82.1,
  jako ostatni pull request, po pozostałych; 0.81.2 jako plan awaryjny (pytanie w sekcji 9).
- „Nie aktualizować” — rozważone dla wszystkich siedmiu: odrzucone, bo Descheduler i metrics-server są o jedną
  wersję Kubernetes w tyle, a CloudNativePG, MetalLB i metrics-server niosą poprawki bezpieczeństwa.

## 4. Kolejność i grupowanie w pull requesty

Zasady: rosnące ryzyko; zależności z `flux/cluster/infrastructure.yaml` (nic z tej siódemki nie zależy od
innej pozycji z tej siódemki, więc kolejność wynika z ryzyka i zasięgu); jeden pull request naraz;
komponenty z przerwą w ruchu (MetalLB, CloudNativePG) w oknie serwisowym, z dala od nocnych kopii zapasowych
(vzdump nocą, migawki CloudNativePG 01:00 codziennie i poniedziałki 02:00/02:30).

| Kolejność | Pull request | Repozytorium | Ryzyko | Okno serwisowe |
|---|---|---|---|---|
| 1 | `chore(kube-system): metrics-server 3.14.0, descheduler 0.37.0` (dwa niezależne, bezstanowe, bez zależnych) | flux-home-system | niskie | nie |
| 2 | `chore(reflector): 10.0.81` | flux-home-system | niskie | nie |
| 3 | `chore(headlamp): 0.46.0` | flux-homeapps | niskie | nie |
| 4 | `chore(metallb): 0.16.2` | flux-home-system | średnie | tak (krótka przerwa ruchu przychodzącego) |
| 5 | `chore(cloudnativepg): 0.29.2` | flux-home-system | średnie | tak (restart primary authentik/firecrawl) |
| 6 | `chore(tekton): operator 0.82.1` | flux-home-system | wysokie | tak (brak trwających PipelineRunów) |

Pull request 1 łączy dwa komponenty, bo oba są bezstanowe, w tym samym namespace, bez zależnych Kustomizacji
i z trywialnym rollbackiem. Gdyby któryś zawiódł, revert całego pull requesta jest tańszy niż dwa osobne
cykle przeglądu. Reszta osobno — każdy ma własny zasięg awarii.

```d2
direction: right
pr1: "1. metrics-server + descheduler\n(niskie)"
pr2: "2. reflector\n(niskie)"
pr3: "3. headlamp\nflux-homeapps (niskie)"
pr4: "4. metallb\n(średnie, okno)"
pr5: "5. cloudnativepg\n(średnie, okno)"
pr6: "6. tekton operator\n(wysokie, okno)"
pr1 -> pr2: "zielona weryfikacja"
pr2 -> pr3: "zielona weryfikacja"
pr3 -> pr4: "zielona weryfikacja"
pr4 -> pr5: "zielona weryfikacja"
pr5 -> pr6: "zielona weryfikacja"
```

## 5. Procedura wspólna (każdy pull request)

**Przed:**

```bash
flux get kustomizations --all-namespaces --context admin@k8s     # wszystkie Ready=True
flux get helmreleases --all-namespaces --context admin@k8s       # wszystkie Ready=True
kubectl get nodes --context admin@k8s                            # 3x Ready
```

**Walidacja lokalna (flux-home-system):**

```bash
yamllint .
uvx flux-local test --enable-helm --path flux/cluster --sources flux-system
flux build kustomization <nazwa> --path ./flux/infrastructure/<katalog> --dry-run
```

**Po merge'u do `main`:**

```bash
flux reconcile kustomization flux-system --namespace flux-system --with-source --context admin@k8s
flux get helmreleases --namespace <namespace> --context admin@k8s
flux get kustomizations --all-namespaces --context admin@k8s
```

Kryterium wspólne: HelmRelease `Ready=True` z komunikatem „Helm upgrade succeeded … with chart <nazwa>@<nowa
wersja>”, wszystkie Kustomizacje `Ready=True` po maksymalnie 10 minutach.

**Rollback wspólny:** `git revert` pull requesta i push do `main` (pin wraca do starej wersji; nigdy nie
usuwać pinu ani bloku HelmRelease/Kustomization). Jeśli HelmRelease utknie w stanie failed po revercie:
`flux reconcile helmrelease <nazwa> --namespace <namespace> --reset --context admin@k8s`
(to samo, co pomogło w lipcu 2026).

## 6. Plan szczegółowy

### Pull request 1 — metrics-server 3.14.0 i Descheduler 0.37.0

- **Przed:** `kubectl top nodes --context admin@k8s` działa (punkt odniesienia);
  `kubectl logs deployment/descheduler --namespace kube-system --tail 50 --context admin@k8s` bez błędów.
- **Zmiana:**
  - `flux/infrastructure/metrics-server/release.yaml` linia 11: `"3.13.1"` → `"3.14.0"`.
  - `flux/infrastructure/descheduler/release.yaml` linia 12: `"0.36.0"` → `"0.37.0"`; usunąć
    `evictSystemCriticalPods: false` i `evictLocalStoragePods: false` (z ich komentarzami) z args `DefaultEvictor`.
- **Walidacja lokalna:** wspólna; dodatkowo `flux build kustomization descheduler --path ./flux/infrastructure/descheduler --dry-run`.
- **Weryfikacja:**
  ```bash
  kubectl get apiservice v1beta1.metrics.k8s.io --context admin@k8s           # Available=True
  kubectl top nodes --context admin@k8s
  kubectl top pods --namespace kube-system --context admin@k8s
  kubectl get deployment metrics-server descheduler --namespace kube-system --output wide --context admin@k8s
  kubectl logs deployment/descheduler --namespace kube-system --since 15m --context admin@k8s
  ```
- **Sukces:** APIService dostępny, `kubectl top` zwraca dane; obrazy `metrics-server:v0.9.0` i
  `descheduler:v0.37.0`; w logach descheduler'a pełny cykl (co 5 minut) bez błędów dekodowania polityki.
- **Rollback:** wspólny. Bez stanu, bez CustomResourceDefinitions.

### Pull request 2 — Reflector 10.0.81

- **Przed:** zanotować listę odzwierciedlonych sekretów:
  `kubectl get secrets --all-namespaces --context admin@k8s --output 'custom-columns=NS:.metadata.namespace,NAME:.metadata.name,FROM:.metadata.annotations.reflector\.v1\.k8s\.emberstack\.com/reflects'`
- **Zmiana:** `flux/infrastructure/reflector/release.yaml` linia 11: `"10.0.57"` → `"10.0.81"`.
- **Weryfikacja:**
  ```bash
  kubectl get deployment reflector --namespace kube-system --output wide --context admin@k8s
  kubectl logs deployment/reflector --namespace kube-system --since 10m --context admin@k8s
  flux get kustomizations shared-secrets authentik victoria-metrics grafana --namespace flux-system --context admin@k8s
  ```
  Test propagacji: wymusić rekoncyliację `shared-secrets`
  (`flux reconcile kustomization shared-secrets --namespace flux-system --context admin@k8s`) i sprawdzić, że
  lista kopii z kroku „przed” jest kompletna, a `metadata.resourceVersion` kopii nadąża za źródłem przy
  następnej zmianie źródła.
- **Sukces:** pod Running bez restartów przez 15 minut, w logach start watcherów Secret/ConfigMap bez wyjątków,
  lista kopii identyczna, zależne Kustomizacje Ready.
- **Rollback:** wspólny. Istniejące kopie przetrwają nawet całkowity brak reflectora.

### Pull request 3 — Headlamp 0.46.0 (repozytorium flux-homeapps)

- **Przed:** zalogować się przez OIDC do `https://headlamp.dev.home` (punkt odniesienia).
- **Zmiana:** `jabbas/flux-homeapps`, `internal-apps/headlamp.yaml` linia 25: `"0.43.0"` → `"0.46.0"`; usunąć
  nieaktualny komentarz z linii 21–24.
- **Walidacja lokalna** (brak CI w tym repozytorium):
  ```bash
  helm template headlamp headlamp --repo https://kubernetes-sigs.github.io/headlamp/ --version 0.46.0 --namespace internal-apps --values <values wyciągnięte z HelmRelease>
  kubectl apply --dry-run=server --filename internal-apps/headlamp.yaml --context admin@k8s
  ```
- **Weryfikacja:**
  ```bash
  flux reconcile kustomization internal-apps --namespace flux-system --with-source --context admin@k8s
  flux get helmreleases headlamp --namespace internal-apps --context admin@k8s
  kubectl get pods --namespace internal-apps --context admin@k8s
  ```
  Ręcznie: logowanie OIDC przez authentik, wylogowanie, widok wtyczki Flux.
- **Sukces:** chart `headlamp@0.46.0`, pod Ready, logowanie i wtyczka Flux działają.
- **Rollback:** revert w `flux-homeapps`.

### Pull request 4 — MetalLB 0.16.2 (okno serwisowe)

- **Przed:**
  ```bash
  kubectl get services --all-namespaces --context admin@k8s --field-selector spec.type=LoadBalancer --output wide
  kubectl get pods --namespace metallb-system --output wide --context admin@k8s
  kubectl get ipaddresspools,l2advertisements --namespace metallb-system --context admin@k8s
  ```
  Zanotować przypisane adresy EXTERNAL-IP (szczególnie obu Traefików).
- **Zmiana:** `flux/infrastructure/metallb/release/release.yaml` linia 34: `"0.16.1"` → `"0.16.2"`.
- **Weryfikacja:**
  ```bash
  flux get helmreleases metallb --namespace metallb-system --context admin@k8s
  kubectl rollout status daemonset/metallb-speaker --namespace metallb-system --context admin@k8s
  kubectl rollout status daemonset/metallb-frr-k8s --namespace metallb-system --context admin@k8s
  kubectl rollout status deployment/metallb-frr-k8s-statuscleaner --namespace metallb-system --context admin@k8s
  kubectl logs daemonset/metallb-speaker --namespace metallb-system --since 10m --context admin@k8s
  kubectl get services --all-namespaces --context admin@k8s --field-selector spec.type=LoadBalancer --output wide
  curl --head https://authentik.dev.home
  ```
- **Sukces:** wszystkie pody na nowych obrazach (`speaker:v0.16.2`, `frr-k8s:v0.0.27`), EXTERNAL-IP identyczne jak
  przed, usługi `*.dev.home` odpowiadają, w logach speakerów po zakończeniu rolloutu brak błędów memberlist.
- **Rollback:** wspólny; ponownie spodziewać się krótkiej niespójności memberlist podczas rolloutu w dół.
  Jeśli statuscleaner utknie w Pending (port 19443): sprawdzić zdarzenia
  `kubectl describe pod --namespace metallb-system --selector app.kubernetes.io/component=statuscleaner --context admin@k8s`.

### Pull request 5 — CloudNativePG 0.29.2 (okno serwisowe)

- **Przed:**
  1. Wszystkie trzy klastry `Cluster in healthy state`:
     `kubectl get clusters.postgresql.cnpg.io --all-namespaces --context admin@k8s`.
  2. Świeża kopia zapasowa każdego klastra — migawka wolumenu na żądanie (zasób `Backup` z
     `method: volumeSnapshot` dla `authentik-stack-db`, `firecrawl-firecrawl-stack-db`, `homebudget-db`),
     poczekać na `completed`:
     `kubectl get backups.postgresql.cnpg.io --all-namespaces --context admin@k8s`.
     Dodatkowo, jak przy lipcowym upgradzie authentik, logiczny zrzut `pg_dumpall` bazy authentik
     (przechowywany lokalnie kilka dni).
  3. Nie startować w trakcie zaplanowanych migawek (01:00, poniedziałki 02:00/02:30) ani nocnego vzdump.
  4. Uprzedzić, że SSO (authentik) będzie niedostępne przez ok. minutę.
- **Zmiana:** `flux/infrastructure/cloudnativepg/release.yaml` linia 11: `"0.29.0"` → `"0.29.2"`.
- **Weryfikacja:**
  ```bash
  flux get helmreleases cloudnativepg-operator --namespace cloudnativepg-system --context admin@k8s
  kubectl get deployment cloudnativepg-operator-cloudnative-pg --namespace cloudnativepg-system --output wide --context admin@k8s
  kubectl get clusters.postgresql.cnpg.io --all-namespaces --watch --context admin@k8s
  kubectl get pods --all-namespaces --selector cnpg.io/cluster --output 'custom-columns=NS:.metadata.namespace,NAME:.metadata.name,READY:.status.containerStatuses[0].ready,BOOTSTRAP:.spec.initContainers[0].image' --context admin@k8s
  kubectl logs deployment/cloudnativepg-operator-cloudnative-pg --namespace cloudnativepg-system --since 30m --context admin@k8s
  flux get kustomizations cloudnativepg authentik --namespace flux-system --context admin@k8s
  ```
- **Sukces:** operator na `cloudnative-pg:1.30.2`; wszystkie 6 podów instancji ma init container z obrazem
  1.30.2 i są Ready; wszystkie trzy klastry wracają do `Cluster in healthy state` z 2/2 gotowymi instancjami;
  logowanie przez authentik działa; homebudget i firecrawl odpowiadają; obrazy PostgreSQL bez zmian.
- **Rollback:** wspólny (operator 1.30.2 → 1.30.0 to downgrade w obrębie patchy; wywoła kolejny rolling update
  instancji). Przy uszkodzeniu danych: odtworzenie z migawki z kroku „przed” (nowy Cluster z `bootstrap.recovery`).

### Pull request 6 — Tekton Operator 0.82.1 (okno serwisowe)

- **Przed:**
  1. Przeczytać pełne release notes operatora 0.82.0 i 0.82.1 (lista wersji komponentów, zgłoszenie o
     SharedResource) oraz Pipelines 1.16–1.18 — punkty niezweryfikowane z sekcji 2.
  2. Brak trwających PipelineRunów:
     `kubectl get pipelineruns --all-namespaces --context admin@k8s`.
  3. Punkty odniesienia:
     ```bash
     kubectl get tektonconfig,tektonpipeline,tektontrigger,tektondashboard,tektonpruner --context admin@k8s
     kubectl get deployments --namespace tekton-pipelines --context admin@k8s
     kubectl get deployment el-github --namespace ci --output 'jsonpath={.metadata.annotations.deployment\.kubernetes\.io/revision}' --context admin@k8s   # dziś 2330
     ```
- **Zmiana:** `flux/infrastructure/tekton/release/release.yaml` linia 22: `"0.81.1"` → `"0.82.1"`.
  Values bez zmian (nie ustawiać `controllers`). **Nigdy nie usuwać tego HelmRelease ani Kustomizacji
  `tekton-release`** — chart szablonuje CustomResourceDefinitions, odinstalowanie kasuje kaskadowo wszystkie
  zasoby Tektona.
- **Weryfikacja:**
  ```bash
  flux get helmreleases tekton-operator --namespace tekton-operator --context admin@k8s
  kubectl get pods --namespace tekton-operator --context admin@k8s
  kubectl get tektonconfig,tektonpipeline,tektontrigger,tektondashboard,tektonpruner --context admin@k8s
  kubectl get tektoninstallersets --context admin@k8s
  kubectl get deployments --namespace tekton-pipelines --context admin@k8s
  flux get kustomizations tekton-release tekton-config tekton-ci tekton-dashboard --namespace flux-system --context admin@k8s
  kubectl get deployment el-github --namespace ci --output 'jsonpath={.metadata.annotations.deployment\.kubernetes\.io/revision}' --context admin@k8s
  ```
  Test funkcjonalny: wypchnąć commit do repozytorium aplikacji i potwierdzić pełny przebieg PipelineRun
  (webhook → EventListener → PipelineRun → status commita na GitHubie); otworzyć Tekton Dashboard.
- **Sukces:** TektonConfig `READY=True` z wersją `v0.82.1`; Pipelines/Triggers/Dashboard/Pruner Ready na
  nowych wersjach; ten sam zestaw Deploymentów w `tekton-pipelines` co przed (żadnych schedulera, proxy
  multi-cluster, Chains, Results, PipelinesAsCode, Shipwright); rewizja `el-github` wzrosła o najwyżej 2 i stoi
  przez 30 minut; wzorcowy PipelineRun zakończony sukcesem.
- **Rollback:** wspólny revert przywraca chart 0.81.1 i CustomResourceDefinitions; operator 0.81.1 przeinstaluje
  komponenty w starszych wersjach. **Downgrade Pipelines nie jest oficjalnie wspierany przez upstream** —
  przy problemie preferować naprawę do przodu (np. korekta TektonConfig), a revert traktować jako ostateczność.
  Wariant awaryjny przed rollbackiem: 0.81.2 (decyzja właściciela, sekcja 9).

## 7. Ocena ryzyka — podsumowanie

| Komponent | Ryzyko | Uzasadnienie |
|---|---|---|
| metrics-server | niskie | tylko obraz; bez stanu; awaria = brak `kubectl top` i metryk dla ewentualnych HorizontalPodAutoscalerów |
| Descheduler | niskie | dopasowanie do Kubernetes 1.37; mniejsze uprawnienia; bez stanu i zależnych |
| Reflector | niskie | tylko obraz; istniejące kopie sekretów przetrwają awarię; szeroki zasięg zależności, stąd osobny pull request |
| Headlamp | niskie | tylko obraz i dodane klucze; narzędzie administracyjne; ale bez bramki CI |
| MetalLB | średnie | rollout sieci przychodzącej, niezgodność memberlist w trakcie rolloutu, skok FRR o dwie wersje minor |
| CloudNativePG | średnie | patch operatora, ale wymuszony rolling restart 6 instancji i restart primary dla authentik (SSO) |
| Tekton Operator | wysokie | minor operatora + skok Pipelines 1.15 → 1.18, zmiany RBAC i listy kontrolerów, niezweryfikowane notatki, trudny rollback, historia pętli rolloutu `el-github` |

## 8. Dług i rzeczy poza zakresem (jawnie odłożone)

- Renovate nie działa od lipca 2026 (patrz pytania) — bez tego te aktualizacje będą się powtarzać ręcznie.
- `flux-homeapps` nie ma żadnej walidacji CI dla HelmReleasów.
- Klastry `authentik-stack-db` i `firecrawl-firecrawl-stack-db` są na PostgreSQL 18.4; 18.7 zawiera poprawki CVE
  (homebudget już jest na 18.7). To zmiana `imageName` w innych plikach — osobny plan.
- Headlamp: init container `headlamp-plugin-flux:latest` z `imagePullPolicy: Always` jest nieprzypięty.
- metrics-server 0.9.1 (obraz) jest dostępny, ale nie w chartcie 3.14.0 — poczekać na kolejny chart.
- Komentarze w `flux/infrastructure/tekton/config/config.yaml` odnoszą się do „0.81.1” — zaktualizować po PR 6.

## 9. Otwarte pytania do właściciela

1. Renovate: czy aplikacja Mend Renovate jest nadal zainstalowana na obu repozytoriach? Brak jakichkolwiek
   pull requestów od lipca i brak issue „Dependency Dashboard” sugeruje, że nie działa. Czy naprawić przed tymi
   aktualizacjami (wtedy Renovate otworzy te pull requesty sam), czy robić je ręcznie teraz?
2. Okno serwisowe dla pull requestów 4–6: kiedy krótka przerwa ruchu `*.dev.home` i ok. minuta bez SSO są
   akceptowalne?
3. Tekton: 0.82.1 (rekomendacja) czy bezpieczniejszy 0.81.2 teraz, a 0.82.x później?
4. Descheduler: zgoda na usunięcie dwóch przestarzałych argumentów `DefaultEvictor` w tym samym pull requeście
   (zachowanie bez zmian)?
5. CloudNativePG: czy wystarczy migawka wolumenu na żądanie, czy także `pg_dumpall` dla firecrawl i homebudget
   (nie tylko authentik)?
