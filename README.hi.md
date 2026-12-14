<div align="center">

<a href="https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Apex FPS Fix — Windows पर Apex Legends के लिए फ्री FPS boost और settings optimizer">
</a>

<h1>Apex FPS Fix — Apex Legends में FPS बढ़ाने और settings optimize करने का फ्री tool</h1>

<p>
<b>Apex FPS Fix</b> Windows 10 और 11 के लिए एक फ्री, open-source <b>Apex Legends FPS booster और settings optimizer</b> है, जो <b>videoconfig.txt</b>, <b>launch options</b> और कुछ Windows settings को ठीक से tune करके <b>FPS drops और stutter ठीक करता है</b>।<br>
इसके बाद यह <b>config को lock कर देता है ताकि season update उसे बार-बार reset न करे</b>। हर बदलाव लागू होने से पहले दिखाया जाता है, उसका backup बनता है, और एक click में restore किया जा सकता है। MIT license, कोई account नहीं, कोई ads नहीं।
</p>

<p>
<a href="https://github.com/typhoonhealerfly/apex-fps-fix/releases"><img src="https://img.shields.io/github/downloads/typhoonhealerfly/apex-fps-fix/total?style=flat-square&labelColor=171717&color=262626&label=downloads" alt="Apex FPS Fix के कुल downloads"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-262626?style=flat-square&labelColor=171717" alt="MIT license"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-262626?style=flat-square&labelColor=171717" alt="Windows 10 और Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <b>हिन्दी</b> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;·&nbsp;
<a href="https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest">Releases</a> ·
<a href="#features">फ़ीचर्स</a> ·
<a href="#download-and-install">Install</a> ·
<a href="#anti-cheat-and-safety">Anti-cheat</a> ·
<a href="#faq">FAQ</a>
</p>

<img src="assets/gifs/apply-fps-fixes.gif" width="92%" alt="Apex FPS Fix demo: Apply 9 fixes पर click, Apex Legends का हर fix एक-एक करके लागू होता है, फिर Undo पुरानी settings वापस ले आता है">

</div>

---

<a id="at-a-glance"></a>
## एक नज़र में

| | |
|---|---|
| **यह क्या है** | सिर्फ़ Apex Legends के लिए बना FPS booster और settings optimizer |
| **कीमत** | फ्री। कोई paid version नहीं, कोई account नहीं, कोई ads नहीं |
| **License** | MIT, पूरी तरह open source |
| **Platforms** | Windows 10 और 11 (64-bit); EA app या Steam वाला Apex Legends |
| **Data** | कोई telemetry नहीं। एकमात्र network request GitHub Releases पर update check है, जिसे आप बंद कर सकते हैं |
| **मुख्य फ़ीचर्स** | before/after अनुमान के साथ 9 one-click fixes, read-only lock वाला `videoconfig.txt` editor, आपके refresh rate के हिसाब से launch options, 1% low के साथ Firing Range benchmark, backups और one-click restore |
| **क्या बदलता है / क्या कभी नहीं छूता** | `videoconfig.txt`, आपके paste किए launch options, Windows power plan, Game Bar captures, GPU scheduling और DirectX shader cache बदलता है। कभी code inject नहीं करता, game memory नहीं पढ़ता, DirectX hook नहीं करता और game files में बदलाव नहीं करता |
| **Anti-cheat** | Apex Legends में Easy Anti-Cheat है; इस app का कोई भी हिस्सा game process को नहीं छूता। कोई भी third-party tool EA या Respawn की तरफ़ से कोई वादा नहीं कर सकता |
| **किसका विकल्प** | YouTube / Reddit के manual guides, Razer Cortex, Hone |

<a id="contents"></a>
## विषय-सूची

- [यह क्या करता है](#what-it-does)
- [फ़ीचर्स](#features)
- [Download और install](#download-and-install)
- [Quick start](#quick-start)
- [Guides और दूसरे boosters से तुलना](#comparison-with-guides-and-other-boosters)
- [किन हालात में काम आता है](#use-cases)
- [Anti-cheat और safety](#anti-cheat-and-safety)
- [Backup और restore](#backup-and-restore)
- [FAQ](#faq)
- [Roadmap](#roadmap)
- [Contribute कैसे करें](#contributing)
- [License और disclaimer](#license-and-disclaimer)

<a id="what-it-does"></a>
## यह क्या करता है

Apex Legends में FPS कैसे बढ़ाएं, इस पर ज़्यादातर guides आख़िर में वही कुछ steps बताते हैं: `videoconfig.txt` edit करो, दो-तीन launch options लगाओ, कुछ Windows settings बदलो, और अगले season patch के बाद सब दोबारा करो। Apex FPS Fix ये steps आपके लिए करता है और साफ़-साफ़ दिखाता है कि उसने क्या बदला।

- **ख़ास Apex Legends के लिए।** यह आपकी मौजूदा `videoconfig.txt`, आपका GPU, VRAM और monitor पढ़ता है, और आपके PC के हिसाब से values सुझाता है, कोई generic preset नहीं।
- **पूरी पारदर्शिता।** कुछ भी लिखने से पहले हर value *अभी → सुझाई गई* के रूप में दिखाई जाती है। कुछ भी किसी "boost" button के पीछे छिपा नहीं है।
- **वापस लिया जा सकता है।** हर बदलाव से पहले backup save होता है। पहली बार चलाने पर ली गई आपकी original settings कभी delete नहीं होतीं।
- **फ्री और open source।** MIT license, कोई account नहीं, कोई ads नहीं, कोई telemetry नहीं।

Screenshots वाले test PC पर (RTX 3070, Ryzen 7 5800X3D, 240 Hz monitor, 1080p, Firing Range) average **162 से 214 FPS** और 1% low **88 से 139 FPS** हो गया। आपका result आपके hardware पर और इस पर निर्भर करता है कि पहले आपकी settings क्या थीं।

<a id="features"></a>
## फ़ीचर्स

<table>
<tr>
<td width="50%" valign="top">

### before और after अनुमान के साथ one-click fixes
**Fixes** screen पर 9 fixes असर के हिसाब से क्रम में दिखते हैं: सभी CPU cores पर rendering (`mat_queue_mode 2`), adaptive resolution बंद, कम shadows और volumetric light, आपकी VRAM में फिट होने वाला texture budget, नया DirectX shader cache, आपके refresh rate के हिसाब से FPS cap और 3 Windows settings। जो चीज़ आप रखना चाहते हैं उसका tick हटा दें, फिर **Apply** पर click करें।

</td>
<td width="50%"><img src="assets/screenshots/apex-fps-fixes.png" width="100%" alt="Apex FPS Fix की fixes screen: Apex Legends में 9 fixes से 52 FPS तक बढ़ सकते हैं, average 162 से 214 FPS और 1% low 88 से 139 FPS"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/apex-videoconfig-settings.png" width="100%" alt="Apex का videoconfig.txt editor, जिसमें मौजूदा और सुझाई गई values हैं और read-only lock है ताकि update से settings reset न हों"></td>
<td width="50%" valign="top">

### read-only lock वाला videoconfig.txt editor
`videoconfig.txt` की हर बदली गई line साथ-साथ देखें: मौजूदा value, सुझाई गई value, और आसान भाषा में वह क्या करती है। **Lock file** (file lock करें) file को read-only कर देता है ताकि season patch उसे overwrite न कर सके; update के बाद Apex settings reset होने की यही आम वजह है। Game में graphics बदलने से पहले इसे unlock कर दें।

</td>
</tr>
<tr>
<td width="50%" valign="top">

### आपके monitor के लिए launch options
Apex FPS Fix आपका refresh rate पहचानकर आपके लिए launch options बना देता है: 240 Hz monitor पर `+fps_max 237 -novid` (refresh rate माइनस 3, जो NVIDIA Reflex के साथ अच्छा काम करता है)। `-fullscreen` या `-preload` जैसे optional options समझाए गए हैं, और `-high` को "सलाह नहीं दी जाती" के रूप में mark किया गया है। Line copy करें और EA app या Steam में paste कर दें।

</td>
<td width="50%"><img src="assets/screenshots/apex-launch-options.png" width="100%" alt="Apex Legends के best launch options: 240 Hz monitor के लिए +fps_max 237 और -novid, साथ में EA app और Steam में इन्हें कहाँ paste करना है"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/fps-benchmark.gif" width="100%" alt="Firing Range में Apex Legends FPS benchmark: fixes के बाद की FPS line 60 seconds में बनती है और average FPS 162 से 214 हो जाता है"></td>
<td width="50%" valign="top">

### Built-in benchmark
पहले और बाद में Firing Range में 60 seconds चलाएं। Apex FPS Fix, PresentMon की मदद से Windows से frame times record करता है और average FPS, 1% low और frame time एक ही chart पर दिखाता है, ताकि किसी video पर भरोसा करने के बजाय आप ख़ुद देख सकें कि आपके PC पर किसी बदलाव से फ़ायदा हुआ या नहीं।

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Backups और one-click restore
हर बदलाव से पहले config, launch options और Windows settings का backup save होता है, साथ में एक weekly backup और पहली बार चलाने पर ली गई आपकी original settings भी। कोई backup चुनें, देखें कि क्या-क्या वापस बदलेगा, और **Restore** पर click करें।

</td>
<td width="50%"><img src="assets/screenshots/apex-settings-backup-restore.png" width="100%" alt="Apex FPS Fix backups: backup से Apex Legends settings, videoconfig.txt और launch options restore करें"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/apex-fps-fix-settings.png" width="100%" alt="Apex FPS Fix settings: पहचाना गया game folder, monitor, GPU और CPU, patch reset चेतावनी और config lock"></td>
<td width="50%" valign="top">

### Settings
Game folder, launcher, monitor, GPU और CPU अपने-आप पहचान लिए जाते हैं। आप चाहें तो patch से settings reset होने पर चेतावनी चालू कर सकते हैं, config को locked रख सकते हैं, weekly backups बना सकते हैं और uninstall करते समय अपनी original settings restore कर सकते हैं।

</td>
</tr>
</table>

<a id="download-and-install"></a>
## Download और install

| | Package | Link / command |
|---|---|---|
| **Windows 10 / 11** (64-bit) | Installer `.exe` | [ApexFPSFix-Setup-1.0.0-x64.exe](https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest/download/ApexFPSFix-Setup-1.0.0-x64.exe) |
| | Portable `.zip` | [ApexFPSFix-1.0.0-portable-x64.zip](https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest/download/ApexFPSFix-1.0.0-portable-x64.zip) |
| | winget | `winget install ApexFPSFix.ApexFPSFix` |
| | Scoop | `scoop bucket add extras && scoop install apex-fps-fix` |

**ज़रूरतें:** Windows 10 या 11 (64-bit), EA app या Steam से install किया हुआ Apex Legends। साइज़ लगभग 9 MB। Admin rights सिर्फ़ एक बार माँगे जाते हैं, केवल GPU scheduling setting के लिए (यह restart के बाद लागू होती है)।

> Releases signed होते हैं और उनके साथ SHA-256 checksums आते हैं। सिर्फ़ [GitHub Releases](https://github.com/typhoonhealerfly/apex-fps-fix/releases) से ही download करें।

<a id="quick-start"></a>
## Quick start

1. **Apex Legends बंद करें** और Apex FPS Fix खोलें। यह game और आपकी config file ख़ुद ढूंढ लेता है।
2. **Fixes** screen पर **fixes देखें** और **Apply 9 fixes** पर click करें। पहले backup save होता है।
3. **Launch options** screen से **launch options copy करके** EA app या Steam में paste करें, फिर game शुरू करें।

Optional: step 2 से पहले और step 3 के बाद Firing Range में benchmark चलाएं, ताकि आपके PC पर फ़र्क़ दिख सके।

<a id="comparison-with-guides-and-other-boosters"></a>
## Guides और दूसरे boosters से तुलना

| | **Apex FPS Fix** | हाथ से करने वाले guides (YouTube, Reddit) | पैसे वाले "FPS boosters" | Razer Cortex | Hone |
|---|:---:|:---:|:---:|:---:|:---:|
| कीमत | **फ्री (MIT)** | फ्री | एक बार का payment या subscription | फ्री | फ्री tier और paid plan |
| Apex Legends के लिए बना | हाँ | हाँ | आमतौर पर generic | नहीं, general game booster | कुछ games के लिए presets |
| `videoconfig.txt` edit करता है | हाँ, एक-एक value | हाथ से | अलग-अलग | नहीं | अलग-अलग |
| लागू करने से पहले हर बदलाव दिखाता है | हाँ | हर बदलाव आप ख़ुद करते हैं | कभी-कभार | आंशिक रूप से | आंशिक रूप से |
| Backup और one-click restore | हाँ | Manual copy | अलग-अलग | आंशिक रूप से | आंशिक रूप से |
| Patch reset के ख़िलाफ़ read-only lock | हाँ | हाथ से | कभी-कभार | नहीं | हमारी जानकारी में नहीं |
| Before और after benchmark | हाँ | नहीं | अलग-अलग | FPS counter | आंशिक रूप से |
| Open source | हाँ | लागू नहीं | कभी-कभार | नहीं | नहीं |

Manual guides यह सीखने का अच्छा तरीका हैं कि हर setting क्या करती है, और Apex FPS Fix भी वही सलाह मानता है। बस यह समय बचाता है और backup रखता है। Razer Cortex और Hone बड़े tools हैं जो कई games और पूरे Windows को कवर करते हैं; Apex FPS Fix एक ही game पर ज़्यादा गहराई से काम करता है।

<sub>v1.0.0 तक की सार्वजनिक रूप से उपलब्ध जानकारी पर आधारित, सुधार का स्वागत है। Products अक्सर बदलते रहते हैं। अगर यहाँ कुछ गलत है, तो कृपया [issue खोलें](https://github.com/typhoonhealerfly/apex-fps-fix/issues)। Trademarks उनके मालिकों के हैं।</sub>

<a id="use-cases"></a>
## किन हालात में काम आता है

### Fights में Apex Legends FPS drops कैसे ठीक करें
Fights में FPS drops आमतौर पर shadows, volumetric light और adaptive resolution की वजह से होते हैं। **Fixes** screen भारी settings को कम करती है और बाकी settings वैसी ही रखती है। Benchmark का 1% low नंबर बताता है कि drops कम हुए या नहीं।

### Apex stutter कैसे ठीक करें
नए इलाके load होते समय stutter अक्सर इस वजह से होता है कि texture budget आपकी VRAM के लिए बहुत बड़ा है या shader cache पुराना है। Apex FPS Fix `stream_memory` को आपके card के हिसाब से set करता है और DirectX shader cache साफ़ करता है। इसके बाद पहला match थोड़ा कम smooth रहता है, जब तक shaders दोबारा बनते हैं।

### हर update के बाद Apex settings reset हो जाती हैं
Season patches अक्सर `videoconfig.txt` को बदल देते हैं। File को lock करें (read-only) और *Warn me when a patch resets my settings* (patch से settings reset होने पर चेतावनी दें) चालू करें। अगर फिर भी reset हो जाए, तो एक click में आख़िरी backup restore करें।

### Low-end PC या laptop पर Apex Legends
4 GB GPU या laptop पर texture budget और shadow fixes सबसे ज़्यादा मायने रखते हैं। App आपकी VRAM के हिसाब से values चुनता है, और benchmark बताता है कि किसी बदलाव से फ़ायदा हुआ या नहीं। यह GPU को उसकी असली क्षमता से तेज़ नहीं बना सकता; यह उन settings को हटाता है जिनकी कीमत ज़्यादा है और जो दिखने में लगभग एक जैसी लगती हैं।

### 144 Hz और 240 Hz के लिए best Apex launch options
`+fps_max` को अपने refresh rate माइनस 3 पर set करें (144 Hz पर `141`, 165 Hz पर `162`, 240 Hz पर `237`) और `-novid` लगाएं। पुराने guides के ज़्यादातर दूसरे launch options मौजूदा builds में कुछ नहीं करते या problems पैदा कर सकते हैं।

<a id="anti-cheat-and-safety"></a>
## Anti-cheat और safety

Apex Legends में Easy Anti-Cheat है। Apex FPS Fix सिर्फ़ वही करता है जो आप ख़ुद game menus, config files और Windows settings में हाथ से कर सकते हैं:

| यह करता है | यह कभी नहीं करता |
|---|---|
| `videoconfig.txt` edit करता है, वही file जिसे in-game video menu लिखता है | Game में code inject करना या DLLs load करना |
| उस file को read-only करता है | Game memory पढ़ना या लिखना |
| EA app या Steam में paste करने के लिए launch options देता है | DirectX hook करना या game के ऊपर overlay बनाना |
| Windows power plan, Game Bar captures और GPU scheduling बदलता है | Game files, game process या Easy Anti-Cheat में बदलाव करना |
| DirectX shader cache साफ़ करता है | Game में input भेजना या match में कुछ भी automate करना |
| Benchmark के दौरान Windows से frame times पढ़ता है (PresentMon) | आपके खेलते समय चलना, जब तक आप benchmark शुरू न करें |

कोई भी चीज़ game process को नहीं छूती। फिर भी, कोई भी third-party tool EA या Respawn की तरफ़ से कोई वादा नहीं कर सकता, और यह tool भी नहीं करता। अगर उनके नियम बदलते हैं, तो उनके नियमों का पालन करें।

<a id="backup-and-restore"></a>
## Backup और restore

<img src="assets/gifs/restore-backup.gif" width="92%" alt="Backup से Apex Legends settings restore करना: videoconfig.txt की values, launch options और Windows settings save की गई स्थिति में लौट आती हैं">

- **हर बदलाव से पहले** backup save होता है: config file, launch options और वे Windows settings जिन्हें app ने छुआ।
- एक **weekly backup** 8 हफ़्तों तक रखा जाता है। पहली बार चलाने पर ली गई आपकी **original settings** कभी delete नहीं होतीं।
- Restore करने से पहले मौजूदा स्थिति एक नए backup के रूप में save हो जाती है, इसलिए restore को भी undo किया जा सकता है।
- Backups साधारण files हैं, जो `%LOCALAPPDATA%\ApexFPSFix\backups` में रहती हैं। चाहें तो आप `videoconfig.txt` को हाथ से वापस copy कर सकते हैं।
- *Restore original settings on uninstall* (uninstall पर original settings restore करें) चालू हो, तो uninstall करने पर सब कुछ पहले जैसा हो जाता है।

<a id="faq"></a>
## FAQ

<details>
<summary><b>क्या Apex FPS Fix फ्री है?</b></summary>

हाँ। यह MIT license के तहत फ्री और open source है। कोई paid version नहीं, कोई account नहीं और कोई ads नहीं।
</details>

<details>
<summary><b>क्या Apex FPS Fix इस्तेमाल करने से ban हो सकता है?</b></summary>

कोई भी tool EA या Respawn की तरफ़ से इसका वादा नहीं कर सकता, लेकिन Apex FPS Fix सिर्फ़ वही करता है जो आप हाथ से कर सकते हैं। यह game की अपनी settings file बदलता है, आपको launch options देता है और कुछ Windows settings बदलता है। कोई भी चीज़ game process को नहीं छूती, और न कोई injection है, न memory access। देखें [Anti-cheat और safety](#anti-cheat-and-safety)।
</details>

<details>
<summary><b>Update के बाद Apex Legends मेरी settings reset क्यों कर देता है?</b></summary>

Season patches कभी-कभी `videoconfig.txt` को default values से बदल देते हैं। File को read-only करने के लिए **Lock file** चालू करें, ताकि patch उसे overwrite न कर सके। Game में graphics बदलने से पहले इसे unlock कर दें, वरना वे बदलाव save नहीं होंगे।
</details>

<details>
<summary><b>Apex Legends की videoconfig.txt file कहाँ होती है?</b></summary>

`%USERPROFILE%\Saved Games\Respawn\Apex\local\videoconfig.txt`। EA app और Steam दोनों के लिए यही है। Apex FPS Fix इसे अपने-आप ढूंढ लेता है और आपके लिए खोल भी सकता है।
</details>

<details>
<summary><b>Apex Legends के लिए best launch options कौन से हैं?</b></summary>

`+fps_max` को अपने refresh rate माइनस 3 पर set करें (जैसे 240 Hz पर `+fps_max 237`) और intro video skip करने के लिए `-novid`। `-fullscreen`, `-refresh` और `-preload` सिर्फ़ ख़ास मामलों में मदद करते हैं। `-high` से शायद ही कभी फ़ायदा होता है और इससे stutter हो सकता है।
</details>

<details>
<summary><b>क्या इससे stutter और FPS drops ठीक होंगे?</b></summary>

हाँ, अगर वे settings की वजह से हैं: यह shadows, volumetric light, adaptive resolution, texture budget, shader cache और power plan ठीक करता है। यह server lag, overheating, भरी हुई drive या ख़राब driver को ठीक नहीं कर सकता। आपके PC पर क्या बदला, यह देखने के लिए पहले और बाद में benchmark चलाएं।
</details>

<details>
<summary><b>क्या यह low-end PC या laptop पर मदद करता है?</b></summary>

हाँ, अक्सर तेज़ PC से भी ज़्यादा, क्योंकि छोटे GPUs पर texture budget और shadow settings ज़्यादा भारी पड़ती हैं। Laptop पर charger लगाकर रखें: battery पर Windows GPU को सीमित कर देता है, चाहे आप कोई भी settings इस्तेमाल करें।
</details>

<details>
<summary><b>सब कुछ undo कैसे करूँ?</b></summary>

**Backups** खोलें, *Original settings* चुनें और **Restore** पर click करें। या *Restore original settings on uninstall* चालू करके uninstall करें। देखें [Backup और restore](#backup-and-restore)।
</details>

<details>
<summary><b>क्या यह Steam और EA app दोनों के साथ काम करता है?</b></summary>

हाँ। Config file दोनों के लिए एक ही है। Launch options text के रूप में दिखाए जाते हैं, जिन्हें आप अपने launcher में paste कर सकते हैं।
</details>

<details>
<summary><b>क्या Apex FPS Fix कोई data भेजता है?</b></summary>

नहीं। कोई telemetry नहीं है। एकमात्र network request GitHub Releases पर update check है, और आप इसे **Settings** में बंद कर सकते हैं।
</details>

<a id="roadmap"></a>
## Roadmap

- [x] before और after अनुमान के साथ **Fixes** screen
- [x] read-only lock वाला `videoconfig.txt` editor
- [x] आपके refresh rate के हिसाब से launch options
- [x] Firing Range में benchmark (PresentMon)
- [x] Backups, weekly backups और one-click restore
- [ ] Battery पर और charger लगे laptop के लिए profiles
- [ ] Steam बंद होने पर Steam launch options सीधे लिखना
- [ ] Spanish, Portuguese और German translations

Ideas और votes [Discussions](https://github.com/typhoonhealerfly/apex-fps-fix/discussions) में दें।

<a id="built-with"></a>
## किससे बना है

<p>
<img src="https://img.shields.io/badge/Rust-core-262626?style=flat-square&labelColor=171717&logo=rust&logoColor=f0f0f0" alt="Rust">
<img src="https://img.shields.io/badge/Tauri-2-262626?style=flat-square&labelColor=171717&logo=tauri&logoColor=f0f0f0" alt="Tauri">
<img src="https://img.shields.io/badge/TypeScript-UI-262626?style=flat-square&labelColor=171717&logo=typescript&logoColor=f0f0f0" alt="TypeScript">
<img src="https://img.shields.io/badge/PresentMon-frame%20times-262626?style=flat-square&labelColor=171717" alt="PresentMon">
</p>

UI का source [`design/`](design/DESIGN.md) में है। इस README का हर screenshot और GIF उसी से render किया गया है।

<a id="contributing"></a>
## Contribute कैसे करें



<a href="https://github.com/typhoonhealerfly/apex-fps-fix/graphs/contributors"><img src="https://contrib.rocks/image?repo=typhoonhealerfly/apex-fps-fix" alt="Apex FPS Fix के contributors"></a>

### Star history

<a href="https://star-history.com/#typhoonhealerfly/apex-fps-fix&Date">
  <img src="https://api.star-history.com/svg?repos=typhoonhealerfly/apex-fps-fix&type=Date&theme=dark" alt="Apex FPS Fix का star history chart" width="600">
</a>

<a id="license-and-disclaimer"></a>
## License और disclaimer

Apex FPS Fix [MIT License](LICENSE) के तहत जारी किया गया है। यह "जैसा है" (as is) दिया जाता है; इसका इस्तेमाल आप अपने जोखिम पर करते हैं। जो कुछ भी आपके लिए ज़रूरी है उसका backup रखें, और game की terms of service का पालन करें।

Electronic Arts Inc. या Respawn Entertainment से इसका कोई संबंध नहीं है और न ही उनके द्वारा इसका समर्थन किया गया है। Apex Legends, Electronic Arts Inc. का trademark है।

---

<div align="center">

**अगर Apex FPS Fix से आपकी मदद हुई, तो repo को star दें ताकि दूसरे players भी इसे ढूंढ सकें।**

<sub>कीवर्ड: Apex Legends में FPS कैसे बढ़ाएं · Apex FPS drop कैसे ठीक करें · Apex stutter कैसे ठीक करें · Apex lag fix · Apex videoconfig.txt · Apex settings reset fix · Apex best launch options · low-end PC पर Apex Legends · apex legends fps kaise badhaye · apex lag kaise thik kare · Windows के लिए फ्री Apex settings optimizer</sub>

</div>
