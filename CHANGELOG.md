# Changelog

Reusable workflow changes, newest first. Konzumenti pinují **explicitní semver tag**
(`@v2.5.12`); movable `@v2` byl smazán 2026-08-31 (zamrzlý na `9d18565`, viz README).

## v2.5.25 — GitHub Release: poznámky od předchozí verze téže aplikace, selhání nezastaví nasazení

- **`app-release.yml`, krok „Create GitHub Release“**: předchozí značka se hledá přes API podle prefixu aplikace
  (nejvyšší nižší `X.Y.Z`) a předává se jako `--notes-start-tag`. Incident 2026-12-28 (bvv-platform,
  bvv-notification-hub 0.10.0, run 52344942717): GitHub si vybral `tradefairs-llm-v0.1.0`, poznámky měly 126 990 znaků
  (limit 125 000), API vrátilo 422 a `deploy-prod` se přeskočil, i když značka, obraz i bump v `main` existovaly.
- Nepodaří-li se GitHub Release vytvořit, krok vypíše `::warning::` a nasazení pokračuje. Už existující Release není chyba,
  běh jde tedy bezpečně zopakovat.

## v2.5.24 — Pojistka proti zastaralému PR image při promotion (`on_stale_pr_image`)

- **`app-deploy-test.yml`, krok „Resolve PR image"**: po nalezení `:pr-<head sha>` image
  ověří, že rodič (squash) merge commitu je předkem hlavy PR (`gh api
  compare/<parent>...<head>` → `behind_by`, jen API, bez klonu). Incident 2026-11-13
  (bvv-platform #1188/#1189, bvv-directory-api): PR větev vznikla před #1188, deploy po
  merge #1189 jen přeznačil její image na `…-test-<merge sha>` a test 17 h běžel bez #1188.
  Počítají se jen chybějící commity zasahující relevantní cesty (vše kromě `docs/`, `*.md`
  a `apps/<jiná appka>/`; při prázdném `appPath` jen `docs/` a `*.md`); neúplný seznam
  souborů (API limit 300) se bere jako relevantní.
- **Nový vstup `on_stale_pr_image`** (`warn` | `rebuild` | `fail`, výchozí `warn` = dnešní
  chování, promotion proběhne). Zastaralost je v každém režimu vidět jako `::warning::` s počty
  (commitů, souborů, relevantních souborů). `rebuild` nepřeznačí a spadne do záložního
  rebuildu merge commitu (docker i crane dle `imageStrategy`; funguje i s
  `require_pr_image: true` — explicitní opt-in, ne tiché fail-open, které TD-684 zrušil).
  `fail` shodí job. Nelze-li aktuálnost ověřit (compare API selže, merge commit nemá právě
  jednoho rodiče): `warn` promuje, `rebuild` rebuilduje, `fail` padá.
- Rebase-merge (více commitů, rodič není poslední commit main před merge) se nepodporuje;
  org používá squash.
- Kontraktní test (`test:promotion-contract`) hlídá novou pojistku. Callery se bumpují zvlášť.

## v2.5.23 — beze změny workflow (jen kontraktní test)

- Tag vznikl 2026-11-14 omylem o krok dřív, než byla mergnuta změna pro v2.5.24. Obsahem je
  v2.5.22 + oprava kontraktního testu pojistky záložního rebuildu (#73); workflow soubory jsou
  shodné s v2.5.22. Tag se nemaže ani nepřesouvá; callery ho nepoužívají.

## v2.5.22 — „Resolve PR image" vypíše chybu `gh api`

- **`app-deploy-test.yml`, krok „Resolve PR image"**: volání `gh api …/commits/<sha>/pulls`
  už nezahazuje stderr (`2>/dev/null`). Incident 2026-11-13: na self-hosted runnerech
  st2104 chybělo `gh` (exit 127) a tři deploye bvv-platform spadly s hláškou
  „permissions/transient" bez viditelné příčiny. Stderr se zachytí do dočasného souboru
  a v chybové větvi vypíše ve skupině `gh api stderr (exit N)`; hláška uvádí exit kód.
  Větvení (`require_pr_image=true` → error, jinak warning + rebuild) a úspěšná cesta
  beze změny; hlídá `npm run test:promotion-contract` (Case A).
- `app-release.yml` má stejný vzor na třech místech (`gh … 2>/dev/null || true`) —
  neměněno; self-hosted runner pro release musí mít `gh` nainstalované.
- Callery (`bvv-platform` `deploy-affected.yml`) se bumpují zvlášť, až tag existuje.

## v2.5.21 — Secrety se nikdy nevypisují do logu

- **`app-release.yml` a `app-deploy-test.yml`: krok „Apply SOPS secret"** už
  nepipuje `sops -d | kubectl apply` přímo do logu. Incident 2026-10-08: neplatná
  base64 hodnota v `data:` vyvolala chybu `kubectl apply`, která vypíše celý patch
  včetně `last-applied-configuration`, tedy hodnoty všech klíčů produkčního Secretu.
  Nová inline funkce `apply_sops_secret` pouští ven jen stdout odpovídající
  `^secret/<name> (configured|unchanged|created)$` a stderr nahrazuje kategorií
  chyby (není base64 / duplicitní klíč / obecná hláška bez detailu). `pipefail`,
  `|| exit 1` per soubor a pád kroku při selhání `sops -d` zůstávají.
- Funkce je inline (reusable workflow nemůže volat skript z jiného repa bez
  checkoutu) a v obou workflow musí být byte-identická — hlídá
  `scripts/test-apply-sops-secret.mjs` (`npm run test:apply-sops-secret`).
- Callery (`bvv-platform` `release-app.yml`, `deploy-affected.yml`) se bumpují
  zvlášť, až tag existuje.

## v2.5.19 — preflight hledá workflow podle jména z inputu

- **Nový input `deployTestWorkflow`** (string, default `deploy-test.yml`).
  Krok „Test-env preflight" měl název workflow zadrátovaný jako
  `deploy-test.yml` — jméno z doby před ADR-071, kdy měla každá appka vlastní
  repo. V monorepu `bvv-platform` se na test nasazuje přes `deploy-affected.yml`
  a soubor `deploy-test.yml` **neexistuje v žádném repu org** (ověřeno
  code searchem), takže volání vracelo 404 a kontrola hlásila „inconclusive"
  i po opravě 403 z v2.5.18. Default zachovává chování pro případné konzumenty
  se starým jménem; `bvv-platform` si předá své.
- Varování nově uvádí, které jméno se hledalo — dřív tvrdilo „no deploy-test.yml
  workflow" bez ohledu na skutečně použitou hodnotu.
- **Opraven komentář u `permissions:`**, který od v2.5.18 tvrdil, že scope nelze
  doplnit u callera. Je to naopak: caller musí scope **udělit**, reusable ho pak
  může jen zúžit. Scope deklarovaný jen tady a chybějící u callera shodí běh
  jako `startup_failure` ještě před prvním jobem — přesně to se stalo na
  bvv-platform běhu 34370753959.
- Chování zůstává **advisory** (TD-224): krok nikdy nefailuje release.
- Callery se bumpují zvlášť, až tag existuje.

## v2.5.18 — Test-env preflight skutečně kontroluje (actions: read + SHA guard)

- **`app-release.yml`: doplněn scope `actions: read`** do top-level
  `permissions:`. Krok „Test-env preflight" volá
  `GET /actions/workflows/deploy-test.yml/runs`, který ten scope vyžaduje. Od
  org-wide read-only `GITHUB_TOKEN` (TradeFairs, 2026-08-31) vracelo volání 403,
  takže advisory kontrola „test ns běží current main HEAD" **vždy** skončila jako
  inconclusive a nikdy nic nezachytila. Opravit to u callera nejde — vlastní
  `permissions:` blok reusable workflow je strop, volající ho může jen zúžit.
- **Chybový JSON se už nepřijme jako SHA.** `gh api --jq` při neúspěšném
  požadavku tiskne surové tělo odpovědi; `.workflow_runs[0]` na chybovém objektu
  nematchne, takže filtr nemá co odstranit a JSON projde na stdout — větev
  `[ -z "$LATEST" ]` se pak neuplatnila a do warningu se vypsal celý blob
  `{"message":"Resource not accessible by integration"...}` místo SHA (viděno na
  bvv-platform run 34359207450). Nově se gatuje na exit status a hodnota se
  přijme jen jako 40 hex znaků.
- Chování zůstává **advisory** (TD-224): krok stále nikdy nefailuje release.
- Callery se bumpují zvlášť, až tag existuje.

## v2.5.14 — setup-buildx v deploy-test jen pro `imageStrategy: docker`

- **`app-deploy-test.yml`: `docker/setup-buildx-action` je gatovaný
  `if: inputs.imageStrategy == 'docker'`** — stejná podmínka a tvar výrazu jako
  v `app-release.yml`. Při `crane` (default flotily) běží v build jobu jen
  promotion PR image (`docker buildx imagetools inspect/create`), které vystačí
  s buildx CLI pluginem předinstalovaným na runneru (liv26: buildx v0.35.0).
  Setup krok tam byl jen zbytečný download buildx binárky z GitHub releases —
  a při jeho výpadku shazoval promotion, přestože k ní nebyl potřeba.
- Krok `buildx_opts` už gatovaný byl; žádný krok crane cesty výstupy setupu
  nečte (`steps.buildx_opts.*` konzumuje jen docker fallback build).
- Callery se bumpují zvlášť, až tag existuje.

## v2.5.13 — release-bump PR se merguje squashem

- Doplněno zpětně 2026-09-02: tag existoval bez sekce v changelogu.
  `app-release.yml` — `gh pr merge --merge` na `bvv-platform`
  (`allow_merge_commit=false`) padal až po vzniku tagu a image, prod zůstal na
  staré verzi; opraveno na `--squash` (#58).

## v2.5.12 — deploy nastavuje image tag i v refresh job ConfigMapě

- **`app-deploy-test.yml`: nový krok „Set image tag in refresh job ConfigMap".**
  `environments/test/<slug>/refresh-job-cm.yaml` nese šablonu Jobu, kterým
  `bvv-test-admin` kopíruje prod data do testu. Image v ní byl natvrdo plovoucí
  `ghcr.io/tradefairs/<slug>:test` — a ten **v containerd na liv11 neexistuje**
  (`k3s ctr images ls -q | grep -c ':test'` → 0, zatímco osm CM ho žádalo).
  Krok „Pull image into k3s containerd" importuje výhradně `$IMAGE:$IMAGE_TAG`.
- **Kubelet by ho tedy musel stáhnout z GHCR, jenže všechny `ghcr-pull-secret`
  ve flotile jsou mrtvé** — pět namespaců nese pět různých tokenů a GHCR odmítá
  každý z nich (403). Doměřeno 2026-09-01 podem s explicitně připojeným Secretem
  a `imagePullPolicy: Always`; běžící pody flotily nedokazují nic, protože ta na
  kubelet pull nespoléhá (verzované tagy + `IfNotPresent` nad importovaným
  image). Refresh Job byl jediný workload, který pull skutečně potřeboval.
- **Řešení:** dát CM tentýž verzovaný tag jako Deploymentu. Image už v containerd
  je, `IfNotPresent` ho najde lokálně a pull secret není potřeba vůbec.
  Kustomize `images:` transformer to udělat NEMŮŽE — obsah ConfigMapy je pro něj
  neprůhledný řetězec (ověřeno: render přepsal image Deploymentu a tentýž image
  uvnitř `data:` nechal na `:test`).
- Krok je měkký na neexistenci souboru (appka refresh mít nemusí), ale tvrdý na
  změnu tvaru: chybějící `image: $IMAGE:<tag>` řádek shodí deploy, místo aby
  tiše nasadil rozbitý refresh.

## v2.5.11 — chybějící namespace.yaml není tichý skip

- Doplněno zpětně 2026-09-01: tag existoval bez sekce v changelogu.
  `app-deploy-test.yml` — krok zakládající namespace hledal `namespace.yaml`
  podle slugu a appku sdílející namespace tiše přeskočil (#56).

## v2.5.10 — aplikují se všechny `*.enc.yaml`, ne jen `secrets.enc.yaml`

- Doplněno zpětně 2026-09-01: tag existoval bez sekce v changelogu.
  Deploy aplikuje glob `"$SECRET_DIR"/*.enc.yaml`, takže vedle hlavního Secretu
  projdou i vedlejší (např. `prod-readonly-secret.enc.yaml`) (#55).

## Nezatagováno — úklid (2026-08-31)

- **`app-ci.yml` smazán.** Neměl jediného živého callera: org-wide `gh search code`
  nenašel žádný `uses:` odkaz mimo historické `.codex/tasks/` a docs. Po konsolidaci
  ADR-071 dělá CI monorepové `ci-affected.yml` v `bvv-platform` (detekce podle
  změněných cest); poslední konzument — thin caller v šabloně `bvv-app-template` —
  zmizel s bvv-platform PR #486, který smazal celý mrtvý šablonový
  `.github/workflows/`. `app-ci.yml` navíc nikdy nedostalo input `appPath`
  (na rozdíl od `app-deploy-test.yml`), takže by v monorepo layoutu nefungovalo.
  Soubor zůstává ve všech historických tazích `v2.4.1`…`v2.5.9`, takže smazání
  z `main` nemůže rozbít pinovaného konzumenta.
- **Dependabot** (`.github/dependabot.yml`) sleduje `github-actions` ekosystém.
  Doplňuje SHA piny actions napříč flotilou (bvv-platform PR #483 a sesterské
  commity v `infra-liv11`/`k2-mcp`/`platform-workspace`) — pin bez automatického
  bumpu zkostnatí. Reusables v tomhle repu Dependabot neaktualizuje: jsou to
  `uses:` na workflow, ne na action.

## v2.5.9 — časné guardy releasu (bare semver, existence prod namespace)

- `app-release.yml` preflight: `releaseVersion` i `nextVersion` musí být holý
  semver (`^[0-9]+\.[0-9]+\.[0-9]+$`). Vstup se `-SNAPSHOT` suffixem dřív
  propadl až do python semver compare a shodil run kryptickým
  `ValueError: invalid literal for int() with base 10: '2-SNAPSHOT'`
  (3 z 8 auditovaných selhání releasů). Teď jasná hláška hned v preflightu:
  suffix přidává workflow samo, caller ho nikdy nezadává.
- `app-release.yml` deploy-prod: nový krok **Verify prod namespace exists**
  hned za **Ensure namespace exists** — `kubectl get namespace "$NS"` s tvrdým
  failem a instrukcí (bootstrap přes infra-liv11 `bootstrap-app.yml`), když
  cílový namespace na clusteru není a nic v gitu ho nezakládá. Auditovaný
  případ bvv-notification-hub 21.8.: release nikdy nebootstrapované appky
  doběhl až do DB migrací a umřel na „namespaces not found". Záměrně AŽ PO
  Ensure kroku: ten namespace legitimně zakládá z
  `environments/prod/<slug>/namespace.yaml` (cattle-not-pets fáze 1), takže
  guard střelí jen u appky, jejíž cílový ns neexistuje a git ho neprovisionuje.

## v2.5.8 — Secret/ConfigMap apply před migrate Jobem

- `app-deploy-test.yml` + `app-release.yml`: kroky **Decrypt and apply SOPS
  secret** a **Apply plaintext config** se teď spouští PŘED **Run DB
  migrations (pre-deploy Job)**, ne až po něm. Migrate Job má stejný
  `envFrom` na `<slug>-env-{test,prod}` Secret jako Deployment, ale jen
  ordering vůči Deploymentu byl ošetřený. Každý dosavadní deploy měl Secret
  živý z předchozího běhu, takže to nevadilo — objevil to až drill fáze 7
  (cattle-not-pets, gis-dms/test rebuild-from-git) na čerstvém namespace bez
  předchozího stavu: migrate Job spadl na `CreateContainerConfigError:
  secret "gis-dms-env-test" not found`. Beze změny chování pro běžný případ
  (Secret už existuje).

## v2.5.6 — deploy zakládá namespace (cattle-not-pets fáze 1)

- `app-deploy-test.yml` + `app-release.yml`: nový krok **Ensure namespace
  exists** hned po resoluci overlaye — `kubectl apply -f
  .infra-liv11/environments/<env>/<slug>/namespace.yaml`, pokud soubor existuje
  (jinak `::notice::` skip: ns `platform`, k2-mcp, nemigrované appky). Ruční
  SSH krok „založ namespace před prvním deployem" tím padá; u existujících
  appek je apply no-op. Viz platform-workspace
  `docs/design/cattle-not-pets.md` fáze 1.

## v2.1.0 — profile inputs for api-internal and admin-prod-only apps (PLAN-131 TD-224)

All new inputs are optional and backward compatible — defaults reproduce the
previous behavior exactly (existing consumers need no caller changes; the only
default-visible addition is the warning-only test-env preflight in
`app-release.yml`, which can never fail a run).

- `app-ci.yml`: new input `buildVerify` (boolean, default `false`) — build the PR
  Docker image **without pushing** (no `:pr-<sha>` tag, no buildcache write) for
  apps without PR-image promotion (ADR-045 admin-prod-only, e.g. bvv-test-admin).
- `app-deploy-test.yml`: new input `smokeMode` (`ingress` | `port-forward`,
  default `ingress`) — `port-forward` smokes `/api/version` through
  `kubectl port-forward svc/<slug> 19891:3000` for cluster-internal apps without
  an IngressRoute (ADR-020, ADR-045 api-internal, e.g. bvv-directory-api).
  Procedure taken from the inline bvv-directory-api `deploy-test.yml`.
- `app-release.yml`: new input `smokeMode` (as above; port-forward uses local
  port 19892 and additionally asserts `environment=production`, matching the
  inline bvv-directory-api `release.yml`).
- `app-release.yml`: new input `skipTestPreflight` (boolean, default `false`) +
  new **advisory** preflight step "test namespace runs current main HEAD"
  (compares the last successful `deploy-test.yml` run on `main` with HEAD via
  the GitHub API). The step is warning-only — it NEVER fails a release, because
  a hard gate would change behavior for existing consumers and would false-fail
  after docs-only commits (`deploy-test` has `paths-ignore`). Prod-only apps
  (ADR-045 admin-prod-only) set `skipTestPreflight: true` to skip it entirely.

## v2.0.x

Pre-CHANGELOG history — see `git log` (PLAN-105 introduction of the reusable
trio, ADR-034 PR-image promotion, TD-115 optional app-ci inputs, PLAN-107
rollout verification rework, liv11 runner pinning).
