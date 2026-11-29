# Leads de la landing MOV → Salesforce

**Estat (29/11/2026, v2): MODE DEMOSTRACIÓ.** El formulari valida i mostra el "Gràcies", però **no envia res** (`SF_CONFIG.enabled = false`). La pàgina és un esborrany local amb `noindex`: no està publicada.

Tot es configura en un sol fitxer: `landing/assets/config.js` (objectes `SF_CONFIG` i `VENTAJA`).

> ⚠️ **Traduccions automàtiques** (EN, FR, IT, RU; l'ES revisat): cal que una persona nativa les revisi abans de publicar. Els textos són a `assets/i18n.js`.

---

## 0 · ⚠️ Quina org? (confirmar amb Ana)

| Alias | oid | Notes |
|---|---|---|
| `cbgb` | `00Dd100000FAQVG` | Posat ara a `SF_CONFIG.oid`. **Podria ser l'org de PROVA.** |
| `cbgb2` | `00Dd100000FNKrv` | **Podria ser la DEFINITIVA.** |

Els IDs `00N…` dels camps personalitzats són propis de cada org: si es canvia d'org, cal tornar a generar-los i canviar-los tots a `SF_CONFIG.fields`.

---

## 1 · Què envia el formulari (Web-to-Lead)

- `action`: `https://webto.salesforce.com/servlet/servlet.WebToLead?encoding=UTF-8`
- `oid`: el de `SF_CONFIG.oid` (ID públic de l'org; no és cap clau secreta)
- `retURL`: la mateixa pàgina amb `?enviat=1[&lang=xx]#gracies` (es calcula sol; ha de ser una URL `https://` real)

| Camp del formulari | `name` Web-to-Lead | Valor |
|---|---|---|
| Nom* · Cognoms* | `first_name` · `last_name` | text |
| Telèfon* | `phone` | validat (9 xifres ES o prefix internacional) |
| Correu* | `email` | validat |
| Empresa | `company` | nom de l'empresa si tria "Empresa"; si no, `Particular` |
| Origen | `lead_source` | `Agencia Barna` |
| Resum complet | `description` | partner, codi, idioma, interès, relació, franja, trucada, ofertes, consentiment (data + text), UTM i missatge |
| Partner | `fields.partner` | `mov` |
| Codi | `fields.codigo` | `BARNA-MOV` (es posa sol si arriba amb `utm_*` o `?codi=`) |
| **Idioma** | `fields.idioma` (`Idioma__c`) | `ca` / `es` / `en` / `fr` / `it` / `ru` |
| Interès* | `fields.interes` | Classes en grup / Entrenament personal / Preparació física jugador/a / Nutrició / Empresa |
| Relació amb el Barna* | `fields.relacio` | Família del club / Jugador/a del club / Seguidor/a / Cap |
| Franja | `fields.franja` | Matí / Tarda / Dissabte / buit |
| Vol trucada | `fields.truquem` | `1` si marca "Sí" |
| Consentiment RGPD | `fields.consentiment` + `consentimentData` | text acceptat (en l'idioma de la pàgina) + data ISO |
| Ofertes de partners (opcional) | `fields.ofertes` | `1` si marca la casella |
| UTM | `fields.utm_source` … `utm_term` | de la URL |

Els valors dels desplegables s'envien sempre en català (igual en tots els idiomes) perquè els picklists siguin únics. Antispam: camp trampa ocult + enviaments de menys de 3 s descartats (sense CAPTCHA de tercers). Caselles RGPD no premarcades. Menors: el formulari demana que l'ompli la mare, el pare o el tutor/a.

---

## 2 · Què falta a Salesforce (ho prepara l'altre agent; aquí NO s'ha tocat res de l'org)

1. Valor **`Agencia Barna`** al picklist `Lead.LeadSource`.
2. **Camps personalitzats a Lead** (noms proposats; si se'n trien d'altres, només cal canviar-los a `config.js`):
   `Partner__c` (Text 50) · `Codigo__c` (Text 30) · **`Idioma__c` (Picklist ca/es/en/fr/it/ru o Text 5)** · `Interes__c` (Picklist) · `Relacion_Barna__c` (Picklist) · `Franja__c` (Picklist) · `Quiere_llamada__c` (Checkbox) · `Consentimiento_texto__c` (Text 255) · `Consentimiento_fecha__c` (Text 30 o DateTime) · `Acepta_ofertas_partners__c` (Checkbox) · `utm_source__c` … `utm_term__c` (Text 100). Seguretat de camp: visibles/editables per a l'usuari del Web-to-Lead.
3. **Web-to-Lead activat** i creador de leads per defecte.
4. **Flow "Lead important"** (record-triggered, en crear Lead; filtre `LeadSource = 'Agencia Barna'` i `Partner__c = 'mov'`) → correu a Ana + contacte de MOV amb nom, telèfon, missatge i enllaç, si es compleix **qualsevol**: `Interes__c` = Entrenament personal, Preparació física jugador/a, Nutrició o Empresa (o `Company` ≠ "Particular") · `Quiere_llamada__c` = true.
5. Contacte de MOV per al correu del Flow: pendent (Ana).

---

## 3 · Com activar el formulari (passos exactes)

1. Confirmar amb Ana l'org (§0) i posar el seu `oid` a `SF_CONFIG.oid`.
2. A aquella org: **Configuració → Web-to-Lead → Crear formulari Web-to-Lead**, afegir tots els camps personalitzats i **Generar**. Copiar el `name` (`00N…`) de cada camp personalitzat.
3. A `assets/config.js`, dins `SF_CONFIG.fields`, substituir cada nom provisional pel seu ID (p. ex. `idioma: '00Nd1000000XXXX'`). Un camp a `''` no s'envia (la info continua a `description`).
4. Canviar **`enabled: false` → `enabled: true`**. L'avís "Mode demostració" desapareix sol.
5. (Prova) `debug: true` + `debugEmail` → Salesforce envia un correu amb el que ha rebut. Treure-ho després.
6. Fer un lead de prova des de la URL publicada (no des del fitxer local) i comprovar el Lead, `Idioma__c`, el codi, les UTM i el correu de "lead important".
7. Cada vegada que s'editi un `.js` o el `.css`, canviar el `?v=20261129b` dels `<link>`/`<script>` d'`index.html` (evita la memòria cau).

---

## 4 · Oferta (`VENTAJA`) i segell exclusiu

- Valors reals de la proposta (famílies 10 %; jugadors 50 € / bo 5 = 235 € / bo 10 = 450 €; extres) a `VENTAJA`; textos per idioma a `OFFER_TXT` (`i18n.js`). Tot surt amb "Segons proposta · pendent de confirmar condicions"; codi i acreditació amb "Pendent d'aprovar per l'Ana". **No s'hi mostra l'aportació econòmica del club.**
- `aprovada: true` → desapareixen les etiquetes i s'afegeixen al JSON-LD la pregunta de famílies, les parts de proposta de la FAQ i els `Offer`.
- `caducitat: 'AAAA-MM-DD'` → passada la data, el bloc s'amaga sol ("Oferta finalitzada"). Ara és buit = "Pendent".
- `exclusivo: true` → segell "Partner oficial i exclusiu del CB Grup Barna" (capçalera, hero, segell giratori i peu). `false` = només "Partner oficial".

---

## 5 · SEO / GEO / AEO — preparat, NO publicat

Fitxers a `landing/`: `sitemap.xml` (6 idiomes amb `xhtml:link` hreflang), `robots.txt` (bots d'IA permesos), `llms.txt`, i la clau IndexNow `57af456541df2eb16022b9b11f9ebc08.txt`.

**En publicar (només amb l'OK d'Ana, mai dijous a la nit):**
1. Substituir el domini provisional `https://cbgrupbarna.com/mov/` pel definitiu a `index.html` (canonical, hreflang, og:url, og:image, twitter:image, logo del JSON-LD), `sitemap.xml`, `robots.txt` i `llms.txt`.
2. A `index.html`, canviar `<meta name="robots" content="noindex, nofollow">` per `<meta name="robots" content="index, follow, max-snippet:-1, max-image-preview:large">`.
3. Pujar el fitxer `57af456541df2eb16022b9b11f9ebc08.txt` a l'arrel del domini (ha de respondre a `https://DOMINI/57af456541df2eb16022b9b11f9ebc08.txt`) i avisar IndexNow:
   ```bash
   curl -s "https://api.indexnow.org/indexnow?url=https://DOMINI/mov/&key=57af456541df2eb16022b9b11f9ebc08"
   ```
   (Si la landing no és a l'arrel, afegir `&keyLocation=https://DOMINI/mov/57af456541df2eb16022b9b11f9ebc08.txt`.)
4. Enviar el sitemap a Search Console i validar el JSON-LD amb Rich Results Test + validator.schema.org.
5. Passar Lighthouse mòbil (objectiu ≥ 95) a la URL publicada.

El contingut en català (oferta, FAQ de 10 preguntes, JSON-LD) és dins l'HTML servit (es veu sense JavaScript); la resta d'idiomes es generen al navegador amb `?lang=xx`.
