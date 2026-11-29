# Leads de la landing MOV → Salesforce (org `cbgb`)

**Estat (29/11/2026): MODE DEMOSTRACIÓ.** El formulari valida i mostra el "Gràcies", però **no envia res** (`SF_CONFIG.enabled = false`). La pàgina és un esborrany local amb `noindex`: no està publicada.

Tot es configura en un sol fitxer: `landing/assets/config.js` (objectes `SF_CONFIG` i `VENTAJA`).

---

## 1 · Què envia el formulari (Web-to-Lead)

- `action`: `https://webto.salesforce.com/servlet/servlet.WebToLead?encoding=UTF-8`
- `oid`: `00Dd100000FAQVG` (ID públic de l'org; no és cap clau secreta)
- `retURL`: la mateixa pàgina amb `?enviat=1#gracies` (es calcula sol; ha de ser una URL `https://` real, no funciona obrint el fitxer en local)

| Camp del formulari | `name` Web-to-Lead | Valor |
|---|---|---|
| Nom* | `first_name` | text |
| Cognoms* | `last_name` | text |
| Telèfon* | `phone` | validat (9 xifres ES o prefix internacional) |
| Correu* | `email` | validat |
| Empresa | `company` | nom de l'empresa si tria "Empresa"; si no, `Particular` |
| Origen | `lead_source` | `Agencia Barna` |
| Resum complet | `description` | partner, codi, interès, relació, franja, trucada, ofertes, consentiment (data + text), UTM i missatge |
| Partner | `SF_CONFIG.fields.partner` | `mov` |
| Codi | `SF_CONFIG.fields.codigo` | `BARNA-MOV` (es posa sol si arriba amb `utm_*` o `?codi=`) |
| Interès* | `SF_CONFIG.fields.interes` | Classes en grup / Entrenament personal / Nutrició / Empresa |
| Relació amb el Barna* | `SF_CONFIG.fields.relacio` | Soci/família del club / Seguidor/a / Cap |
| Franja | `SF_CONFIG.fields.franja` | Matí / Tarda / Dissabte / buit |
| Vol trucada | `SF_CONFIG.fields.truquem` | `1` si marca "Sí" |
| Consentiment RGPD | `SF_CONFIG.fields.consentiment` + `consentimentData` | text acceptat + data ISO |
| Ofertes de partners (opcional) | `SF_CONFIG.fields.ofertes` | `1` si marca la casella |
| UTM | `SF_CONFIG.fields.utm_source` … `utm_term` | de la URL |

Antispam: camp trampa ocult (`hp_website`) + enviaments en menys de 3 s es descarten (sense CAPTCHA de tercers). Les caselles RGPD no venen marcades.

Tota la informació va **també** a `description`, de manera que, encara que falti algun camp personalitzat, el lead no perd dades.

---

## 2 · Què falta a Salesforce (ho prepara l'altre agent; aquí NO s'ha tocat res de l'org)

1. **Valor `Agencia Barna`** al picklist estàndard `Lead.LeadSource` (si no existeix, Salesforce el desa buit).
2. **Camps personalitzats a Lead** (noms d'API proposats; si l'altre agent en tria d'altres, només cal canviar-los a `config.js`):
   - `Partner__c` (Text 50) · `Codigo__c` (Text 30) · `Interes__c` (Picklist) · `Relacion_Barna__c` (Picklist) · `Franja__c` (Picklist) · `Quiere_llamada__c` (Checkbox) · `Consentimiento_texto__c` (Text 255) · `Consentimiento_fecha__c` (Text 30 o DateTime) · `Acepta_ofertas_partners__c` (Checkbox) · `utm_source__c`, `utm_medium__c`, `utm_campaign__c`, `utm_content__c`, `utm_term__c` (Text 100)
   - Seguretat a nivell de camp: visibles i editables per al perfil de l'usuari del Web-to-Lead (Default Lead Creator).
3. **Web-to-Lead activat** (Configuració → Web-to-Lead → Activat; Creador de leads per defecte = Ana o la cua de l'agència).
4. **Flow "Lead important"** (record-triggered, després de crear Lead) → correu a Ana + contacte de MOV amb nom, telèfon, missatge i enllaç al registre, si es compleix **qualsevol**:
   - `Interes__c` = Entrenament personal o Nutrició
   - `Interes__c` = Empresa (o `Company` ≠ "Particular")
   - `Quiere_llamada__c` = true
   - (opcional) Relació = Soci/família i el missatge menciona una 2a persona
   - Filtre previ: `LeadSource = 'Agencia Barna'` i `Partner__c = 'mov'`.
5. **Contacte de MOV** per al correu del Flow: pendent (Ana).
6. Si l'org té reCAPTCHA obligatori al Web-to-Lead, caldrà decidir-ho (ara no se n'usa cap).

---

## 3 · Com activar el formulari (passos exactes)

1. A Salesforce: **Configuració → Web-to-Lead → Crear formulari Web-to-Lead**. Afegeix-hi tots els camps personalitzats de la llista anterior i prem **Generar**. No cal fer servir l'HTML generat: només copia, per a cada camp personalitzat, el seu `name` (té forma `00Nd1000…`).
2. Obre `landing/assets/config.js` i, dins `SF_CONFIG.fields`, substitueix cada nom provisional pel seu ID:
   ```js
   partner: '00Nd1000000AAAA',   // abans 'Partner__c'
   codigo:  '00Nd1000000BBBB',   // abans 'Codigo__c'
   // … i igual amb la resta
   ```
   Un camp que deixis a `''` no s'envia (la info continua dins `description`).
3. Comprova que `SF_CONFIG.oid` és `00Dd100000FAQVG` i `leadSource` és `Agencia Barna`.
4. Canvia **`enabled: false` → `enabled: true`**. L'avís "Mode demostració" desapareix sol.
5. (Prova) Posa `debug: true` i `debugEmail: '<correu d'Ana>'`; Salesforce enviarà un correu amb el que ha rebut. Treu-ho després.
6. Publica la pàgina **només amb l'OK d'Ana** (mai dijous a la nit), a una URL `https://` real. Treu el `noindex` de `index.html` i posa el domini final a `canonical` / `hreflang`.
7. Fes un lead de prova des de la URL publicada i comprova a Salesforce: Lead creat, `LeadSource = Agencia Barna`, `Partner__c = mov`, `Codigo__c = BARNA-MOV`, UTM, i que arriba el correu de "lead important" (marcant "Entrenament personal").
8. Canvia `?v=20261129` dels `<script>` d'`index.html` per la data del dia cada vegada que editis `config.js` (evita que el navegador faci servir la versió antiga).

---

## 4 · Oferta (`VENTAJA`)

Tots els valors (%, codi, caducitat, condicions…) són a `VENTAJA` dins `config.js` i surten marcats "Pendent d'aprovar per l'Ana". Quan Ana i MOV ho aprovin: `aprovada: true` → desapareixen les etiquetes i s'afegeixen al JSON-LD la pregunta del descompte i el `makesOffer`. Passada la `caducitat` (31/01/2027) el bloc s'amaga sol i mostra "Oferta finalitzada — pregunta per la propera".
