# Release Reconciliation Checkpoint — 2026-12-12

Dokumentačný checkpoint auditu. Neobsahuje zmeny zdrojového kódu, binárne
artefakty, heslá, privátne kľúče, tokeny ani obsah `google-services.json`.

| Položka | Hodnota |
| --- | --- |
| Dátum auditu | 12. 12. 2026 |
| Repozitár | `youh4ck3dme/BLESKFAKTURA` |
| Kanonický strom | `$HOME/MCP-ForenzX/repos/BLESKFAKTURA` (v dokumente `$REPO`) |
| Auditovaný commit | `bee999faea9a8e94d149477c5ff60f852df0f373` |
| Metóda | read-only: git, keytool, apksigner, zipalign, bundletool, stat, sha256sum |
| Obmedzenie | Google Play Console nebolo dostupné; identity na strane Play sú **NOT VERIFIED** |

## Legenda stavov

| Značka | Význam |
| --- | --- |
| VERIFIED | overené lokálnym dôkazom v tomto audite |
| NOT VERIFIED | bez autentifikovaného prístupu alebo bez potrebného tajomstva neoveriteľné |
| BLOCKED | bráni vydaniu, kým sa nevyrieši |
| OWNER DECISION REQUIRED | rozhodnutie patrí vlastníkovi projektu |
| RECOMMENDATION | odporúčanie, nie potvrdený fakt |

## 1. Autoritatívna cesta projektu — VERIFIED

| Položka | Hodnota |
| --- | --- |
| Kanonický repo (main worktree) | `$REPO` |
| Aktívny vývojový worktree | `$HOME/kepler/worktrees/BLESKFAKTURA-prepare-google-play-launch-e6d46f02` (branch `kepler/prepare-google-play-launch`, locked) |
| Ďalšie worktrees | `…/BLESKFAKTURA-deploy-woocommerce-app-…`, `…/BLESKFAKTURA-second-development-improvements-workspace-…` (obe locked) |
| Origin | `https://github.com/youh4ck3dme/BLESKFAKTURA.git` |

Dôkaz: `git rev-parse --show-toplevel`, `git remote get-url origin`,
`git worktree list`.

## 2. Autoritatívny commit — VERIFIED

`bee999faea9a8e94d149477c5ff60f852df0f373`
(„Merge pull request #2 from youh4ck3dme/codex/internal-offline-20261116“,
24. 11. 2026).

Dôkaz: `git rev-parse HEAD` = `git rev-parse refs/heads/main` =
`git ls-remote origin refs/heads/main`.

Stav pracovného stromu kanonického repa: čistý, iba untracked `.idea/`
a `bleskova-faktura.code-workspace`. Aktívny vývojový worktree má 11
necommitnutých zmien, ktoré tento checkpoint nemení.

## 3. Kanonický applicationId — VERIFIED pre repo, OWNER DECISION REQUIRED pre Play

**Podľa commitnutej main je kanonický balík `sk.bizagent.bleskovafaktura`.**

| Dôkaz | Miesto | Výsledok |
| --- | --- | --- |
| Gradle v commite | `app/build.gradle.kts:18` (HEAD) | `sk.bizagent.bleskovafaktura` |
| Výskyty v HEAD | `git grep -l` | 18 súborov `sk.bizagent`, 0 súborov `com.vorkei` |
| História premenovania | `git log --all -S"com.vorkei.bleskovafaktura"` | prázdny výstup — nikdy nebol commitnutý |
| Backend | `functions/src/verifier.ts:3` | `EXPECTED_PACKAGE_NAME = "sk.bizagent.bleskovafaktura"` |
| CI | `.github/workflows/android-ci.yml:73` | pinuje Firebase app id `1:356987646276:android:45325d3dea6c248380e711` (klient `sk.bizagent…`) |
| Release skript | `release.sh:11` | `UPLOAD_SHA256=B0169944…` |
| Dokumentácia v HEAD | `docs/` | 7 súborov `sk.bizagent`, 0 súborov `com.vorkei` |

Nedokončené necommitnuté premenovanie v aktívnom worktree: `com.vorkei.bleskovafaktura`
v 5 súboroch (`app/build.gradle.kts`, `ui/screens/SettingsScreen.kt`,
`androidTest/.../ExampleInstrumentedTest.kt`, `test/.../FirestoreEmulatorTestBase.kt`,
`test/.../PlayBillingManagerTest.kt`). `functions/src/verifier.ts` a CI zostávajú
na starom balíku, takže premenovanie je vnútorne nekonzistentné.

Repozitárová identita a identita na strane Google Play Console sú dve rôzne
tvrdenia. Play strana je **NOT VERIFIED** — bez autentifikovaného prístupu
do Console ju nemožno potvrdiť ani vyvrátiť.

## 4. Matica podpisových identít

| Keystore | Typ / alias | Algoritmus | Platnosť | SHA-1 | SHA-256 | Stav |
| --- | --- | --- | --- | --- | --- | --- |
| `$HOME/.secrets/apk/bleskovafaktura-release.jks` (4 458 B, 30. 11. 2026) | PKCS12, alias nezistený | nezistený | nezistená | NOT VERIFIED | NOT VERIFIED | heslo nie je k dispozícii; pokusy sa zámerne nerobili |
| `$HOME/.secrets/apk/bleskovafaktura-upload.jks` (4 360 B, 12. 12. 2026) | PKCS12, `upload`, PrivateKeyEntry | SHA384withRSA, RSA 4096 | 12. 12. 2026 – 29. 4. 2054 | `42:AD:20:C0:C0:9F:34:DD:58:74:C8:6B:DC:6C:94:57:15:76:99:05` | `3380B6455619D5A6BB30EF73C242A6D1C774CD6507175F6192E95F44FBC5082F` | VERIFIED, platný |
| `$HOME/.config/.android/debug.keystore` (2 618 B) | PKCS12, `androiddebugkey` | SHA256withRSA | 5. 12. 2026 – 27. 11. 2056 | `6C:52:1E:98:96:D2:6F:A6:90:F7:93:63:20:71:6E:EE:74:A4:75:18` | `666103F3A180718380954348C6A6BA4848FE832B4DDA543FBAF9B7FE5B0270A6` | VERIFIED, platný |

CI a `release.sh` očakávajú `B016994403F88828911CBDC2CACF5B1834D547ECAB9CCC28BA24C43963463348`.
Táto hodnota sa **nezhoduje so žiadnym lokálnym certifikátom** — BLOCKED.

Gradle má alias pevne `upload` (`app/build.gradle.kts:32`) a default cestu
`rootDir/my-upload-key.jks`; ten súbor v žiadnom strome neexistuje.

## 5. Matica artefaktov

| Artefakt | Balík | vC / vN | min/target | Podpis (SHA-256) | Overenie | 16 KB | Mtime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `$HOME/Plocha/BleskovaFaktura-app-release.aab` (27 452 777 B) | `com.vorkei.bleskovafaktura` | 2 / 1.1 | 24 / 36 | `3380B645…C5082F` | podpísaný (v1) | N/A (AAB) | 12. 12. 14:33 |
| `$HOME/Plocha/BleskovaFaktura-app-release-universal.apk` (46 996 759 B) | `com.vorkei.bleskovafaktura` | 2 / 1.1 | 36 | `3380B645…C5082F` | PASS | PASS | 12. 12. 14:33 |
| `$HOME/Plocha/BleskovaFaktura-app-debug.apk` (71 123 890 B) | `sk.bizagent.bleskovafaktura` | 2 / 1.1 | 36 | `666103F3…70A6` | PASS | PASS | 10. 12. 10:25 |
| `$HOME/Stiahnuté/Bleskova-Faktura-1.1-debug*.apk` (4×, 27 353 724 B) | `sk.bizagent.bleskovafaktura` | 2 / 1.1 | 36 | `9CE1C168…EF8B` (neznámy pôvod) | PASS | PASS | 21. 11. |
| `$REPO/app/build/outputs/apk/debug/app-debug.apk` (71 123 890 B) | `sk.bizagent.bleskovafaktura` | 2 / 1.1 | 36 | `666103F3…70A6` | PASS | PASS | 9. 12. 23:38 |
| `…/prepare-google-play-launch…/app/build/outputs/apk/debug/app-debug.apk` (70 234 077 B) | `com.vorkei.bleskovafaktura` | 2 / 1.1 | 36 | `666103F3…70A6` | PASS | PASS | 8. 12. 14:55 |
| `$HOME/MCP-ForenzX/runtime/vault/CASE-ARF-LOC-*/…/app-release.aab` (1–4 KB) | syntetické forenzné vzorky | — | — | 1 podpísaná, 2 nepodpísané | — | N/A | — |

Plocha AAB a worktree AAB sú bitovo identické (`77e75e21…bf95771`).
Plocha debug APK a `$REPO` debug APK sú identické (`ae888a24…f088576`).

Recenzia retencie: bezpečné ponechať sú podpísaný release AAB a universal APK
(po rozhodnutí o balíku treba prebuild), worktree debug APK s `com.vorkei`
(na test sign-in) a vault vzorky ako forenzný záznam. Obsolete alebo
nekonzistentné sú oba debug APKy s `sk.bizagent` a štyri `Stiahnuté` APKy
s neznámym certifikátom `9CE1C168…`. Žiadny artefakt nebol zmazaný.

## 6. Matica Firebase konfigurácií

Projekt `gen-lang-client-0115180408`, sender `356987646276`, `services: {}`.

| Kópia | SHA-256 (16 znakov) | B | Balíky | Android OAuth klienti |
| --- | --- | --- | --- | --- |
| `…/prepare-google-play-launch/app/google-services.json` | `ff9b77618caf71d7…` | 2 801 | `com.vorkei…` (`1:356987646276:android:8191ba13e7d72ade80e711`) + `sk.bizagent…` (`1:356987646276:android:45325d3dea6c248380e711`) | 0 + 3 |
| worktree root `google-services.json` | `ff9b77618caf71d7…` | 2 801 | identické | identické |
| `$HOME/Stiahnuté/bleskova-faktura/google-services.json` | `ff9b77618caf71d7…` | 2 801 | identické | identické |
| `$REPO/app/google-services.json` | `9ca4c8c1eab76068…` | 2 001 | iba `sk.bizagent…` | 3 |

Hodnoty registrovaných odtlačkov pri `sk.bizagent…`: `56f867…b0e1`,
`e6d356…4f6b`, `a163e5…5a30`. Debug odtlačok `6C:52:1E:…:75:18` sa v žiadnej
kópii nenachádza a klient `com.vorkei…` nemá **žiadneho** Android OAuth klienta.
Dôsledok: Google Sign-In pre `com.vorkei…` padá na `DEVELOPER_ERROR 10` — BLOCKED.
Konfigurácie nie sú jednotné (2 801 B vs 2 001 B) — BLOCKED pre reprodukovateľnosť.

## 7. Google Play pripravenosť

| Fakt | Stav | Dôkaz |
| --- | --- | --- |
| Prítomnosť appky v Play Console | NOT VERIFIED | bez autentifikovaného prístupu |
| Verejný Play Store | 404 pre `com.vorkei.bleskovafaktura`, `sk.bizagent.bleskovafaktura`, `com.vorkei.shop` a 10 variantov; kontrolné balíky 200 | **Nie je dôkaz** neexistencie: draft a interné tracky sú pre anonymný prehliadač vždy 404 |
| Podpísaný AAB | VERIFIED | matica v sekcii 5 |
| Upload identita vs CI fingerprint | BLOCKED | `B0169944…` vs `3380B6…` |
| versionCode | VERIFIED | 2 v AAB aj APK |
| Právne stránky | VERIFIED (ako HTML v `docs/`) | `privacy-policy.html`, `account-deletion.html` |
| Store assets | čiastočné | `docs/play-store/`, PDF listing v `$HOME/Obrázky/` |

## 8. Billing a backend konzistencia

| Zistenie | Dôkaz | Stav |
| --- | --- | --- |
| Verifier vyžaduje `sk.bizagent…` | `functions/src/verifier.ts:124-127` | BLOCKED pre AAB s `com.vorkei…` — každá verifikácia vráti `Package mismatch` |
| INAPP: Firestore commit pred `consume` | `functions/src/verifier.ts:234-260`, `index.ts:45-47` | VERIFIED (správne poradie, retry-safe) |
| Acknowledgement predplatného | `functions/src/verifier.ts:313-314`, `index.ts:73` | VERIFIED |
| Refund / voided purchase | `functions/src/verifier.ts:217` | VERIFIED (odmietnuté) |
| Klientské PENDING a queryPurchases | `app/src/main/java/com/example/data/PlayBillingManager.kt:465,548` | VERIFIED |
| Klientské consume/acknowledge | v `app/src/main` žiadne | VERIFIED (robí server) |
| CI release gate | `.github/workflows/android-ci.yml:119-140` | BLOCKED — vyžaduje 3 secrety + Firebase config; v histórii behov sa neaktivoval, artefakt `bleskova-faktura-release-signed` neexistuje |

## 9. Testovacia základňa

| Položka | Hodnota |
| --- | --- |
| Unit testy (Kotlin) | 28 súborov, 4 976 LOC |
| Instrumentované testy | 2 súbory |
| Backend testy | `functions/test/verifier.test.mjs`, 14 testov |
| Frameworky | JUnit4, Robolectric, Roborazzi, Compose UI test, coroutines-test, Espresso/Runner |
| Pokrytie | žiadny Kover ani JaCoCo v projekte |

Kover je možné pridať bez konfliktu (žiadny coverage plugin, Gradle 9.3.1),
ale vyžaduje zmenu `app/build.gradle.kts` — mimo read-only mandátu tohto auditu.
Kritické nepokryté miesta: reálny Play nákup end-to-end, App Check/Play Integrity
enforcement, refund/RTDN scenáre, invariant balíka (testy ho hardkódujú, čo po
premenovaní maskuje chybu), meranie pokrytia.

## 10. Register blokérov

| # | Severity | Miesto | Aktuálny stav | Očakávaný stav | Korekcia | Akceptačné kritérium |
| --- | --- | --- | --- | --- | --- | --- |
| B1 | CRITICAL | `app/build.gradle.kts:18` vs `functions/src/verifier.ts:3`, `.github/workflows/android-ci.yml:73` | balík rozdvojený | jeden balík vo všetkých vrstvách | OWNER DECISION REQUIRED + zladenie | `git grep` bez výskytu nekanonického balíka |
| B2 | CRITICAL | `$HOME/.secrets/apk/bleskovafaktura-release.jks` | heslo nedostupné, cert neoverený | overiteľná upload identita | reset upload kľúča alebo registrácia nového | CI fingerprint = výstup `keytool` |
| B3 | HIGH | všetky `google-services.json` | `com.vorkei…` bez Android OAuth klienta | config so SHA-1 finálneho balíka | doplniť odtlačok, stiahnuť config | očakávaný hash prítomný v configu |
| B4 | HIGH | `release.sh:11`, `android-ci.yml:150` | konštanta `B0169944…` neoverená | fingerprint zodpovedá reálnemu certu | aktualizovať po rozhodnutí | CI release job prejde |
| B5 | MEDIUM | `$REPO/app/google-services.json` (2 001 B) | duplicitný starší config | jediný zdroj pravdy | nahradiť jedným configom | všetky kópie rovnaký SHA-256 |
| B6 | MEDIUM | `$HOME/Stiahnuté/*.apk` | cert `9CE1C168…` neznámeho pôvodu | žiadne artefakty s neznámou identitou | označiť ako historické | evidencia pôvodu alebo vyradenie |
| B7 | MEDIUM | `.github/workflows/android-ci.yml:119-140` | gate sa nikdy neaktivoval | podpísaný artefakt v CI | secrety + overený fingerprint | artefakt `bleskova-faktura-release-signed` |
| B8 | LOW | `app/build.gradle.kts:29` | default `my-upload-key.jks` neexistuje | default alebo dokumentovaná premenná | nastaviť `KEYSTORE_PATH` | build zlyhá zrozumiteľne, nie matúco |

## 11. Ďalšie kroky

1. OWNER DECISION REQUIRED: zistiť v Play Console, či appka existuje a pod akým
   balíkom (`com.vorkei…` vs `sk.bizagent…`), prípadne či ide len o draft
   alebo interný track.
2. Podľa rozhodnutia zladiť balík v `app/build.gradle.kts`,
   `functions/src/verifier.ts`, CI pine, testoch a dokumentácii.
3. Pri novom balíku zaregistrovať SHA-1 nového kľúča vo Firebase a nahradiť
   všetky kópie `google-services.json` jedným configom.
4. Aktualizovať `UPLOAD_SHA256` v `release.sh` a v CI na skutočný certifikát.
5. Prebuild AAB, znovu overiť podpis a 16 KB, až potom interný test.
6. RECOMMENDATION: pridať Kover a zmerať baseline pokrytia.

## 12. Skóre pripravenosti na vydanie

| Oblasť | Váha | Skóre | Vážené |
| --- | --- | --- | --- |
| Identita aplikácie | 20 | 2/10 | 4,0 |
| Podpisová identita | 15 | 3/10 | 4,5 |
| Artefakty | 10 | 5/10 | 5,0 |
| Firebase | 10 | 4/10 | 4,0 |
| Billing/backend | 15 | 4/10 | 6,0 |
| CI | 10 | 2/10 | 2,0 |
| Testy | 10 | 7/10 | 7,0 |
| Play pripravenosť | 10 | 2/10 | 2,0 |
| **Celkom** | 100 | — | **34,5 / 100 — NOT RELEASABLE** |

## Rozhodnutie, ktoré musí urobiť vlastník

Pod akým balíkom appka existuje v Google Play Console
(`com.vorkei.bleskovafaktura`, `sk.bizagent.bleskovafaktura`, alebo žiadny).
Bez toho nemožno správne zvoliť balík, kľúč ani fingerprint a každá ďalšia
práca je vratná len prestavbou.

## Príloha — read-only reprodukcia

```sh
git -C "$REPO" rev-parse HEAD
git -C "$REPO" ls-remote origin refs/heads/main
git -C "$REPO" grep -l 'sk.bizagent' HEAD | wc -l
git -C "$REPO" log --all -S'com.vorkei.bleskovafaktura' --oneline
keytool -list -v -keystore "$HOME/.secrets/apk/bleskovafaktura-upload.jks"
aapt2 dump badging "$HOME/Plocha/BleskovaFaktura-app-release-universal.apk"
apksigner verify --print-certs "$HOME/Plocha/BleskovaFaktura-app-release-universal.apk"
zipalign -c -P 16 -v 4 "$HOME/Plocha/BleskovaFaktura-app-release-universal.apk"
java -jar bundletool.jar dump manifest --bundle="$HOME/Plocha/BleskovaFaktura-app-release.aab"
```

Heslá sa pri reprodukcii zadávajú interaktívne alebo cez `-storepass:env`;
v žiadnom prípade sa neukladajú do repozitára ani do dokumentácie.
