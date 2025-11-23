LTCS – GitHub Pages (WORKING)
===============================

To demo jest w pełni działające: generator → przegląd ryzyk → edycja/diff → podpis → raport DD.
Wszystko działa po wrzuceniu do GitHub Pages (statycznie).

Instrukcja publikacji:
1) Utwórz repo, np. ltcs-demo.
2) Wgraj CAŁĄ zawartość paczki do katalogu głównego repo.
3) Settings → Pages → Build & deployment → Deploy from a branch → main → /(root).
4) Otwórz https://<login>.github.io/ltcs-demo/ i korzystaj.

Uwagi:
- Templates: templates/nda_pl.mustache, templates/zlecenie_pl.mustache
- Źródła: source_docs/ (Twoje RTFy)
- Dane przepływają przez localStorage (tylko demo).
- Płatności: payment.html – tryby B (Stripe.js + Price ID) i C (Payment Link) – kompatybilne z GitHub Pages.
