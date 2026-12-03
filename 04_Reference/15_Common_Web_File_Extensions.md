# Common Web File Extensions

## 1. Overview

Web applications use different file extensions depending on their programming languages, frameworks, server technologies, and deployment environments.

During directory and file discovery, identifying common extensions helps determine which resources may exist on a web server.

For example:

```text
index.php
admin.aspx
login.jsp
config.json
robots.txt
backup.zip
```

Each extension provides a clue about the possible file type or technology involved.

However, a file extension does not prove which technology is running on a server. Applications can use custom routing, hide extensions, or serve dynamically generated content without exposing the underlying file structure.

This reference covers common web extensions and their relevance to authorized Dirsearch assessments.

---

## 2. Server-Side Programming Extensions

Server-side extensions are associated with files processed by application servers.

| Extension | Technology | Description |
|---|---|---|
| `.php` | PHP | PHP application scripts |
| `.phtml` | PHP | Alternative PHP file extension |
| `.php3` | PHP | Legacy PHP extension |
| `.php4` | PHP | Legacy PHP extension |
| `.php5` | PHP | Legacy PHP extension |
| `.phar` | PHP | PHP archive format |
| `.asp` | Classic ASP | Microsoft Active Server Pages |
| `.aspx` | ASP.NET | ASP.NET Web Forms pages |
| `.ascx` | ASP.NET | ASP.NET user controls |
| `.ashx` | ASP.NET | ASP.NET HTTP handlers |
| `.asmx` | ASP.NET | ASP.NET web services |
| `.cshtml` | ASP.NET Core / Razor | Razor view files |
| `.vbhtml` | ASP.NET / Razor | Razor views using Visual Basic |
| `.jsp` | Java | JavaServer Pages |
| `.jspx` | Java | XML-based JSP documents |
| `.do` | Java frameworks | Commonly used by Java web applications |
| `.action` | Java frameworks | Often associated with Struts applications |
| `.cgi` | CGI | Common Gateway Interface scripts |
| `.pl` | Perl | Perl scripts |
| `.py` | Python | Python source files |
| `.rb` | Ruby | Ruby source files |
| `.erb` | Ruby on Rails | Embedded Ruby templates |
| `.rhtml` | Ruby | Legacy Ruby HTML templates |
| `.cfm` | ColdFusion | ColdFusion templates |
| `.cfml` | ColdFusion | ColdFusion Markup Language |
| `.tcl` | Tcl | Tcl scripts |
| `.sh` | Shell | Shell scripts |

### 2.1 PHP

PHP is widely used in server-side web development.

Common extensions include:

```text
.php
.phtml
.php3
.php4
.php5
.phar
```

Example paths:

```text
index.php
login.php
admin.php
config.php
```

Finding a PHP-related extension may indicate a PHP-based application, but the extension alone does not establish the server's runtime configuration.

### 2.2 ASP.NET

ASP.NET applications may expose extensions such as:

```text
.aspx
.ascx
.ashx
.asmx
.cshtml
```

Examples:

```text
Default.aspx
Login.aspx
Admin.aspx
Web.config
```

The presence of `.aspx` or `.cshtml` can provide useful technology clues, but modern ASP.NET applications may use extensionless routing.

### 2.3 Java Web Applications

Java web applications commonly use:

```text
.jsp
.jspx
.do
.action
```

Example paths:

```text
index.jsp
login.jsp
admin.jsp
```

Modern Java applications may use extensionless routes rather than exposing JSP files directly.

---

## 3. Client-Side Web Extensions

Client-side files are generally delivered to the browser.

| Extension | Technology | Description |
|---|---|---|
| `.html` | HTML | Web page documents |
| `.htm` | HTML | Alternative HTML extension |
| `.xhtml` | XHTML | XML-based HTML documents |
| `.css` | CSS | Stylesheets |
| `.js` | JavaScript | JavaScript source files |
| `.mjs` | JavaScript | JavaScript ES modules |
| `.cjs` | JavaScript | CommonJS modules |
| `.map` | Source Maps | Mapping between generated and original source |
| `.ts` | TypeScript | TypeScript source |
| `.tsx` | TypeScript / React | TypeScript with JSX |
| `.jsx` | JavaScript / React | JavaScript with JSX |
| `.vue` | Vue.js | Vue single-file components |
| `.svelte` | Svelte | Svelte components |
| `.wasm` | WebAssembly | WebAssembly binary modules |
| `.json` | JSON | Structured data |
| `.xml` | XML | Structured markup and data |

### 3.1 HTML

HTML files provide the structure of web pages.

Examples:

```text
index.html
login.html
dashboard.html
admin.html
```

### 3.2 JavaScript

JavaScript files contain client-side application logic.

Examples:

```text
app.js
main.js
bundle.js
config.js
```

A JavaScript file may reveal:

- API endpoints.
- Application routes.
- Feature flags.
- Public configuration.
- References to other resources.

Do not assume that every value found in client-side JavaScript is secret or sensitive.

### 3.3 Source Maps

Source maps commonly use the `.map` extension.

Example:

```text
main.js
main.js.map
```

A source map can help associate generated JavaScript with its original source files.

Depending on the build process, it may expose original filenames, source content, and project structure.

---

## 4. Configuration and Environment Extensions

Configuration files can contain information about application behavior and deployment settings.

| Extension / Filename | Description |
|---|---|
| `.ini` | INI configuration |
| `.conf` | General configuration |
| `.config` | Application configuration |
| `.cfg` | Configuration file |
| `.env` | Environment variables |
| `.properties` | Java-style properties |
| `.yaml` | YAML configuration |
| `.yml` | YAML configuration |
| `.toml` | TOML configuration |
| `.xml` | XML configuration |
| `.json` | JSON configuration |
| `.htaccess` | Apache per-directory configuration |
| `.htpasswd` | Apache password-file convention |
| `web.config` | IIS / ASP.NET configuration |
| `robots.txt` | Crawler directives |
| `sitemap.xml` | Sitemap document |
| `crossdomain.xml` | Legacy Flash cross-domain policy |
| `security.txt` | Security contact and policy information |

### 4.1 Environment Files

Example:

```text
.env
.env.local
.env.development
.env.production
```

Environment files may contain configuration values such as:

- Database connection settings.
- Application environment names.
- Service URLs.
- API configuration.
- Secret references.

If exposed, these files can reveal deployment details. Their actual contents and sensitivity must be assessed in context.

### 4.2 Configuration Files

Examples:

```text
web.config
app.config
database.ini
settings.json
application.yml
```

Configuration files can reveal application structure and operational details.

### 4.3 Robots and Sitemap Files

Common paths:

```text
/robots.txt
/sitemap.xml
```

`robots.txt` contains crawler directives. These directives are not access-control rules.

A sitemap can reveal URLs that are not immediately visible through normal navigation.

---

## 5. Backup and Temporary File Extensions

Backup and temporary files are particularly relevant to web security assessments.

They may contain older versions of application files or copies of configuration and source files.

| Extension | Common Meaning |
|---|---|
| `.bak` | Backup |
| `.old` | Older version |
| `.orig` | Original copy |
| `.backup` | Backup file |
| `.save` | Saved copy |
| `.tmp` | Temporary file |
| `.temp` | Temporary file |
| `.swp` | Editor swap file |
| `.swo` | Editor swap file |
| `.swn` | Editor swap file |
| `.copy` | Copied file |
| `.orig` | Original version |
| `.dist` | Distribution or example file |
| `.default` | Default configuration or file |
| `.sample` | Sample file |
| `.example` | Example file |
| `.disabled` | Disabled file |
| `.inc` | Include file |
| `.log` | Log file |
| `.dump` | Data dump |

### 5.1 Backup Naming Patterns

Backup files do not always use a separate extension.

Examples:

```text
config.php.bak
config.php.old
config.php~
config.bak
config.old
config.orig
```

Some editors and backup tools append suffixes, while others insert additional filename components.

### 5.2 Why Backup Files Matter

An exposed backup may reveal:

- Previous application source code.
- Database connection settings.
- Internal comments.
- Old authentication logic.
- Configuration values.
- Development information.

OWASP recommends reviewing old backup and unreferenced files because they can expose sensitive information.

---

## 6. Archive and Compressed File Extensions

Archive files may contain multiple application files in a single downloadable resource.

| Extension | Format |
|---|---|
| `.zip` | ZIP archive |
| `.tar` | TAR archive |
| `.tar.gz` | Gzip-compressed TAR |
| `.tgz` | Gzip-compressed TAR |
| `.gz` | Gzip compression |
| `.bz2` | Bzip2 compression |
| `.xz` | XZ compression |
| `.7z` | 7-Zip archive |
| `.rar` | RAR archive |
| `.jar` | Java archive |
| `.war` | Java web application archive |
| `.ear` | Java enterprise archive |
| `.phar` | PHP archive |
| `.zst` | Zstandard compression |

Examples:

```text
website.zip
backup.tar.gz
application.war
source-code.7z
```

An exposed archive can contain:

- Source code.
- Configuration files.
- Application assets.
- Database exports.
- Previous deployment versions.

The presence of an archive does not establish what it contains. Contents must be assessed through authorized access and inspection.

---

## 7. Database and Data Export Extensions

Database-related files may contain application data or database structures.

| Extension | Description |
|---|---|
| `.sql` | SQL script or database dump |
| `.sqlite` | SQLite database |
| `.sqlite3` | SQLite database |
| `.db` | Generic database file |
| `.mdb` | Microsoft Access database |
| `.accdb` | Microsoft Access database |
| `.bak` | Often used for database backups |
| `.dump` | Database or data dump |
| `.csv` | Comma-separated values |
| `.tsv` | Tab-separated values |
| `.json` | Structured data |
| `.xml` | Structured data |

Examples:

```text
database.sql
backup.sql
application.sqlite
users.csv
export.json
```

### 7.1 SQL Files

An SQL file can contain:

- Table definitions.
- Database schema.
- Insert statements.
- Stored procedures.
- Application data.

### 7.2 SQLite Files

SQLite databases are commonly stored as single files.

An exposed database file may contain structured application data.

### 7.3 CSV and JSON Exports

Data exports can expose information if they are publicly accessible without authorization.

Always distinguish between a file's extension and its actual content. A filename does not guarantee that the file uses the expected format.

---

## 8. Certificate, Key, and Security-Related Extensions

Security-related files may be used for TLS, authentication, signing, and cryptographic operations.

| Extension | Description |
|---|---|
| `.pem` | PEM-encoded certificate or key material |
| `.crt` | Certificate |
| `.cer` | Certificate |
| `.cert` | Certificate |
| `.key` | Private or public key material |
| `.pub` | Public key |
| `.p12` | PKCS#12 container |
| `.pfx` | PKCS#12 container |
| `.der` | DER-encoded certificate or key |
| `.csr` | Certificate signing request |
| `.jks` | Java KeyStore |
| `.keystore` | Keystore file |
| `.p7b` | PKCS#7 certificate container |
| `.p7c` | PKCS#7 certificate container |

These extensions can indicate cryptographic material or certificate-management files.

**Security note:** Treat potentially exposed private keys and credentials as sensitive. Do not download or access such files unless explicitly authorized by the assessment scope.

---

## 9. Web Server and Platform-Specific Files

Some filenames are associated with particular web servers or application platforms.

| Filename / Extension | Associated Technology | Description |
|---|---|---|
| `.htaccess` | Apache | Per-directory server configuration |
| `.htpasswd` | Apache | Password-file convention |
| `web.config` | IIS | Web application configuration |
| `global.asax` | ASP.NET | Application-level event handling |
| `applicationhost.config` | IIS Express | Server configuration |
| `nginx.conf` | Nginx | Server configuration |
| `httpd.conf` | Apache HTTP Server | Server configuration |
| `server.xml` | Apache Tomcat | Server configuration |
| `context.xml` | Apache Tomcat | Context configuration |
| `pom.xml` | Maven | Java project configuration |
| `build.gradle` | Gradle | Build configuration |
| `package.json` | Node.js | Project metadata and dependencies |
| `composer.json` | PHP / Composer | Dependency configuration |
| `Gemfile` | Ruby / Bundler | Dependency configuration |
| `requirements.txt` | Python | Dependency list |
| `Pipfile` | Python / Pipenv | Dependency configuration |
| `pyproject.toml` | Python | Project and build configuration |

Some of these are filenames rather than extensions. Dirsearch can discover them as paths when they are present in the wordlist.

---

## 10. API and Data-Related Extensions

Modern applications often expose API endpoints and structured data.

| Extension | Description |
|---|---|
| `.json` | JSON response or data file |
| `.xml` | XML response or data file |
| `.yaml` | YAML data |
| `.yml` | YAML data |
| `.graphql` | GraphQL-related file |
| `.proto` | Protocol Buffers definition |
| `.wsdl` | Web Services Description Language |
| `.xsd` | XML Schema |
| `.rss` | RSS feed |
| `.atom` | Atom feed |
| `.csv` | Structured tabular data |
| `.ndjson` | Newline-delimited JSON |
| `.jsonl` | JSON Lines |

Examples:

```text
api.json
openapi.json
swagger.json
schema.graphql
service.wsdl
```

These resources may reveal API structure, data models, or service metadata.

A discovered API specification does not automatically mean that the documented endpoints are accessible or vulnerable.

---

## 11. Static Media and Asset Extensions

Media files are common in web applications and are often served directly to browsers.

| Category | Extensions |
|---|---|
| Images | `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`, `.svg`, `.ico`, `.avif` |
| Audio | `.mp3`, `.wav`, `.ogg`, `.m4a`, `.flac` |
| Video | `.mp4`, `.webm`, `.mov`, `.avi` |
| Fonts | `.woff`, `.woff2`, `.ttf`, `.otf`, `.eot` |
| Documents | `.pdf`, `.docx`, `.xlsx`, `.pptx` |

These extensions are not always useful for application discovery, but they can reveal:

- Static asset directories.
- Public document collections.
- Application branding.
- Download resources.
- Technology-specific frontend assets.

Dirsearch's extension overwrite behavior excludes some extensions, including common media formats. This prevents selected extensions from unnecessarily replacing certain existing file extensions.

---

## 12. Choosing Extensions for Dirsearch

Dirsearch accepts an extension list using `-e` or `--extensions`.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -e php,html,js,json
```

This configures the extension list used during wordlist processing.

### 12.1 Common Extension Set

For an authorized general-purpose lab:

```bash
python3 dirsearch.py \
  -u https://example.com \
  -e php,html,js,json,txt,xml
```

### 12.2 PHP-Oriented Application

```bash
python3 dirsearch.py \
  -u https://example.com \
  -e php,phtml
```

### 12.3 ASP.NET-Oriented Application

```bash
python3 dirsearch.py \
  -u https://example.com \
  -e aspx,ashx,asmx,ascx
```

### 12.4 Java-Oriented Application

```bash
python3 dirsearch.py \
  -u https://example.com \
  -e jsp,jspx,do,action
```

These examples are starting points, not definitive technology fingerprints.

---

## 13. Understanding Dirsearch Extension Processing

Dirsearch does not simply append every selected extension to every wordlist entry by default.

Its behavior depends on the wordlist format and the selected options.

### 13.1 `%EXT%` Placeholder

A wordlist entry such as:

```text
index.%EXT%
```

With:

```bash
-e php,html
```

Can generate:

```text
index
index.php
index.html
```

### 13.2 Force Extensions

Use `-f` or `--force-extensions` to append extensions to wordlist entries.

```bash
python3 dirsearch.py \
  -u https://example.com \
  -e php,html \
  -f
```

### 13.3 Overwrite Extensions

Use `--overwrite-extensions` to apply selected extensions to entries that already contain extensions.

```bash
python3 dirsearch.py \
  -u https://example.com \
  -e php,jsp \
  --overwrite-extensions
```

Some extensions are excluded from overwrite behavior, including `.log`, `.json`, `.xml`, and common media extensions.

### 13.4 Exclude Extensions

Use `-X` or `--exclude-extensions` to exclude selected extensions from wordlist processing.

```bash
python3 dirsearch.py \
  -u https://example.com \
  -X jpg,png,gif
```

For a complete explanation of extension processing, see:

`04_Extension_Handling_Reference.md`

---

## 14. Backup Discovery

Dirsearch provides `--find-backup` to generate backup candidates after a file has been matched.

Example:

```bash
python3 dirsearch.py \
  -u https://example.com \
  --find-backup
```

If Dirsearch discovers:

```text
test.php
```

It can queue candidates such as:

```text
test.php~
test.php.bak
test.bak
```

This is different from applying backup suffixes to every wordlist entry.

The feature dynamically expands candidates from discovered files.

For additional details, see:

`37_Backup_File_Discovery.md`

---

## 15. Common Mistakes

| Mistake | Why It Matters |
|---|---|
| Assuming an extension identifies the server technology | Extensions can be hidden, rewritten, or served as static files |
| Using every possible extension | Creates unnecessary requests and noise |
| Forgetting the `%EXT%` behavior | Extensions may not be appended as expected |
| Using `-f` without understanding its effect | Can generate many additional paths |
| Confusing configuration filenames with extensions | Files such as `web.config` are complete filenames |
| Treating every backup extension as equivalent | Backup naming conventions differ |
| Assuming a `200` response proves a valid file | Custom error pages and wildcard routes can return `200` |
| Downloading sensitive files without authorization | May violate assessment scope and expose confidential data |

---

## 16. Quick Reference

| Category | Common Extensions |
|---|---|
| PHP | `.php`, `.phtml`, `.php5`, `.phar` |
| ASP.NET | `.aspx`, `.ascx`, `.ashx`, `.asmx`, `.cshtml` |
| Java | `.jsp`, `.jspx`, `.do`, `.action` |
| Python | `.py` |
| Ruby | `.rb`, `.erb` |
| HTML | `.html`, `.htm`, `.xhtml` |
| JavaScript | `.js`, `.mjs`, `.cjs` |
| Stylesheets | `.css`, `.scss`, `.sass` |
| Configuration | `.ini`, `.conf`, `.config`, `.env`, `.yaml`, `.yml`, `.toml` |
| Backup | `.bak`, `.old`, `.orig`, `.backup`, `.save` |
| Temporary | `.tmp`, `.temp`, `.swp`, `.swo` |
| Archives | `.zip`, `.tar`, `.gz`, `.7z`, `.rar`, `.war` |
| Database | `.sql`, `.sqlite`, `.sqlite3`, `.db`, `.dump` |
| Certificates | `.pem`, `.crt`, `.cer`, `.key`, `.p12`, `.pfx` |
| API and data | `.json`, `.xml`, `.yaml`, `.graphql`, `.wsdl` |
| Documents | `.pdf`, `.docx`, `.xlsx`, `.pptx` |

---

## 17. Important Notes

1. File extensions are clues, not definitive technology fingerprints.
2. Select extensions based on the target application's observed technologies and authorized assessment scope.
3. Avoid unnecessarily large extension lists.
4. Understand `%EXT%`, `-f`, and `--overwrite-extensions` before generating a large wordlist.
5. Backup files can expose source code and configuration data.
6. Treat credentials, private keys, database exports, and session-related files as sensitive.
7. Validate discovered resources using HTTP response details rather than relying on extensions alone.

---

## 18. Official References

- [Dirsearch Wordlists Documentation](https://github.com/maurosoria/dirsearch/blob/master/docs/wordlists.md)
- [Dirsearch Usage Guide](https://github.com/maurosoria/dirsearch/blob/master/docs/usage.md)
- [OWASP WSTG — Review Old Backup and Unreferenced Files](https://owasp.org/www-project-web-security-testing-guide/latest/06-Configuration_and_Deployment_Management/03-Review_Old_Backup_and_Unreferenced_Files_for_Sensitive_Information/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>DIRSEARCH MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Learn
</p>