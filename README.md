# posmtrade.com

Built copy of the POSMTRADE public site for the own domain https://posmtrade.com (GitHub Pages straight from `main`, `CNAME`).

**Do not edit here – it is updated automatically.** Source: `Aikitdigital123/posmtrade-public-site`
(`~/Projects/posmtrade-stack/public-site`, agent Сайтік). Its workflow job `own-domain` runs after every deploy of its `main`,
builds `npm run hosting -- https://posmtrade.com/` and pushes the result here (deploy key «Actions from posmtrade-public-site»).
`CNAME`, `README.md` and `.nojekyll` are kept by that job.

DNS (Forpsi): apex A 185.199.108.153–185.199.111.153, `www` CNAME `aikitdigital123.github.io`.
The GitHub address https://aikitdigital123.github.io/posmtrade-public-site/ stays (Google OAuth, agent e-mail footers).
