# astro-sky-station (pe scurt)

Hub montat pe trepied pentru astrofotografie. Măsoară cerul și vremea (SQM, nori, temperatură, umiditate, punct de rouă, presiune, fulgere) și comandă benzile încălzitoare.

În **modul astro**, cu laptop, preia toate funcțiile modulului de pe patină: GPS și ora exactă, locația prin Bluetooth la camerele Sony, cablul de declanșare și jurnalul de expuneri. Pe cameră rămân doar cablurile și, opțional, o talpă pasivă de câteva grame pentru contactul X-sync. Așa scade greutatea și consumul de pe cameră și de pe star tracker.

Cu laptopul comunică prin standarde: ASCOM Alpaca, INDI, NMEA și cablu serial de declanșare. Merge deci cu NINA, KStars/Ekos, APT și alte programe.

În **modul teren**, fără laptop, modulul [camera-multigps](https://github.com/roxtaz/camera-multigps) lucrează singur pe patină.

> **Testare:** stația este testată strict împreună cu cele trei camere ale proiectului camera-multigps (Sony α7 III, Canon EOS 5D Mark III, Canon EOS 650D) și cu echipamentul propriu.

Stare: concept (v0.2). Documentația completă e în engleză, în `docs/`.
