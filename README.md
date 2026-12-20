# posmtrade.com

Built copy of the POSMTRADE public site for the own domain https://posmtrade.com (GitHub Pages, Pages straight from `main`).
Do not edit here. Source: `~/Projects/posmtrade-stack/public-site` (agent Сайтік):

    npm run hosting -- https://posmtrade.com/
    rsync -a --delete --exclude .git --exclude .htaccess --exclude CNAME --exclude README.md dist-hosting/ ~/Projects/weby/posmtrade-com/

then commit + push here. The GitHub address https://aikitdigital123.github.io/posmtrade-public-site/ stays as it is (Google OAuth, agent e-mail footers).
