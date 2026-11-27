# Mecânica Bruago

[Português](README.md) · **English**

A web system for an auto repair shop, with customer and service records and a product store. Final project for the Web 2 course of the IT Technical Course at QI, made by Bruno Rocha and Thiago Dias and modernized in 2026. The site itself is in Portuguese.

![Home page with the dashboard](docs/imagens/inicio.png)

## What it does

- **Dashboard:** customer and service totals, with urgent services highlighted.
- **Customers:** create, list, search by any field, edit and delete.
- **Services:** record the service for each car (branch, mechanic, old or Mercosur plate, fuel and urgency), with the same actions.
- **Products:** a Vue 3 store with the list (`produtos/index.php`), one page per product (`produto.php?id=rodas`) and the cart page (`carrinho.php`). There are 4 products (window film, wheels, oil and wiper blades), each with its own stock and price options and a discount badge. You can add to the cart or "Buy now" straight from the product card. The cart has a quick side panel and a full page in an online-store style: photo, unit price and discount, quantity with +/− (limited by stock), a summary with discounts, free pickup at the shop and "Checkout" (demo only, no payment). It is kept in the browser.
- **Lists:** sort by clicking the column title, pagination (10 per page) and, on mobile, each row becomes a card.
- **Forms:** phone, ZIP code (CEP) and plate masks; when you type the CEP, the address shows up as a hint (from the public [ViaCEP](https://viacep.com.br) API, called by the browser; only the CEP is saved, not the address).
- **Light and dark theme:** a button in the top bar; it follows the system theme on the first visit and remembers the choice. `?tema=claro` or `?tema=escuro` in the URL also works.

## Tech stack

- PHP 8.2 or newer (tested on 8.5), no framework
- MySQL 8 or MariaDB (PDO)
- Bootstrap 5, Bootstrap Icons, the Inter font and Vue 3 from a CDN (pinned versions)

## How to run

1. Import the database: `banco/mecanica.sql` through phpMyAdmin or `mysql -u root -p < banco/mecanica.sql`. The sample data is fictional.
2. Copy `config/config.example.php` to `config/config.php` and set the user and password. `config.php` is not committed.
3. Start the server pointing to the `public/` folder:

   ```bash
   php -S localhost:8000 -t public
   ```

   Open <http://localhost:8000>. On XAMPP, go to `http://localhost/mecanica-bruago/public/`.

## Tests

```bash
php tests/executar.php
```

The tests use in-memory SQLite (`pdo_sqlite` extension), so they don't need MySQL.

## Deploying to free hosting (InfinityFree)

Tested with PHP 8.4 and MySQL on the free plan. The host only serves the `htdocs` folder, so the whole project tree goes inside it and an `.htaccess` at the root sends everything to `public/`:

```apache
Options -Indexes
RewriteEngine On
RewriteCond %{REQUEST_URI} !^/public/
RewriteRule ^(.*)$ public/$1 [L]
```

1. In the control panel, create a MySQL database and import `banco/mecanica.sql` through phpMyAdmin **without the `CREATE DATABASE` and `USE` lines** (the host already creates the database, and its name has the account prefix).
2. Upload via FTP, into `htdocs`, the `public/`, `src/` and `templates/` folders and the `.htaccess` above (a hidden file: turn on "show hidden files" in your FTP client).
3. Create `htdocs/config/config.php` **directly on the server**, with the host, user, database name and password shown in the panel (same format as `config/config.example.php`). Never commit this file.
4. If you don't know the account's PHP version, upload a temporary file with `<?php echo PHP_VERSION;` and delete it afterwards. The project needs PHP 8.2 or newer.

> **Warning:** until there is a login, the customer and service pages are open to anyone on the internet (create, edit and delete). Use fictional data only.

## Structure

```text
public/            # the only folder exposed to the browser
├── index.php
├── clientes/      # index.php (list and search), formulario.php (new and edit), excluir.php
├── servicos/      # the same pages for services
├── produtos/      # index.php (list) and produto.php (one product); catalog, cart and side panel in loja.js
├── css/           # estilo.css (light and dark theme)
└── js/            # theme, masks, CEP lookup and delete confirmation
src/               # classes (namespace Mecanica\, autoload in src/bootstrap.php)
├── Banco/         # Conexao (PDO)
├── Modelo/        # Cliente, Servico and enums (Sexo, Filial, Combustivel, Urgencia)
├── Repositorio/   # SQL queries, always parameterized
├── Validacao/     # form rules and normalization
└── Web/           # Html (escaping and formatting), Listagem (sort and page in the URL) and Pagina (redirect, notices, CSRF)
templates/         # shared header, footer and pagination
docs/imagens/      # screenshot used in the README
config/            # config.example.php (connection template)
banco/             # MySQL script
tests/             # dependency-free tests
```

## Security

- Parameterized queries (no SQL injection) and a fixed list of searchable columns.
- All displayed text goes through `htmlspecialchars` (no XSS).
- Forms with a CSRF token; delete only via POST, with confirmation.
- Database password kept out of the repository.
- List sort column and direction only accept values from a fixed list (they never go straight into SQL).

## Next steps

1. **Admin login:** protect customers, services and the dashboard (password with `password_hash`, secure session, first admin created by a local script, no default password in the code).
2. **Open customer sign-up and service requests:** anyone can create an account (role always "customer", set on the server), link it to an existing customer record and request services that the admin tracks.
3. **A real store:** save orders in the database (today "Checkout" is only a demo and the cart lives in the browser).
4. **Laravel version** (separate branch or repository) with a full e-commerce, reusing the database, look and catalog. This plain PHP version stays as the base project.
5. **Clean the Git history:** the first commits still have the old `mecanica.sql` with personal data; removing it requires rewriting the history.

## Photos

The wheel, oil (Ipiranga F1 Master) and wiper blade photos in `public/produtos/imagens/` were provided by the project author; brands and images belong to their owners. If you publish the project commercially, replace them with your own or licensed photos.

## License

[MIT](LICENSE)
