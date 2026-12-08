# MijnServices Dev Guide

> **Status: concept, ter bespreking.** Dit is een voorstel, geen vastgestelde standaard. Het is bedoeld als inspiratie voor VNG-productowners en developers in de community die een nieuw MijnServices-project of een nieuwe implementatie binnen het Common Ground-ecosysteem opstarten.

Dit voorstel beantwoordt twee vragen:

1. **Hoe ontsluit je** een gedeelde bron met kaders, standaarden en werkwijzen, zodat developers én AI-agents ze in een project kunnen gebruiken? (hoofdstuk 3)
2. **Welke kaders en standaarden** gelden er, en hoe pas je ze toe in een project, tot en met requirements, acceptatiecriteria en testmethoden? (hoofdstuk 4 t/m 6)

Achtergrond en afwegingen staan in de [briefing](briefing-gedeelde-bron-mijnservices.md).

**Lees dit document zo:**

| Rol | Begin bij |
|---|---|
| Productowner | [1 Probleem en doel](#1-probleem-en-doel), [4 Catalogus](#4-catalogus-van-standaarden), [7 Beheer](#7-beheer-eigenaarschap-en-open-vragen) |
| Developer of architect | [3 Ontsluiting](#3-ontsluiting-voor-ai-projecten), [5 Requirements](#5-van-standaard-naar-requirements), [6 Nieuw project](#6-een-nieuw-mijnservices-project) |

## 1. Probleem en doel

Wie met MijnServices iets bouwt, krijgt te maken met veel bronnen: API-standaarden (ZGW, Haal Centraal, NLGov), beveiligingskaders (BIO2, ASVS), het Common Ground-lagenmodel, NL Design System en wetgeving. Die staan op verschillende plekken, in verschillende versies, met verschillende eigenaren. Een team (of de AI-agent van dat team) weet daardoor vaak niet:

- welke standaard leidend is voor een keuze;
- welke versie geldt;
- hoe je aantoont dat je eraan voldoet.

**Doel:** één bron die per standaard vastlegt wat er geldt, welke eisen daaruit volgen en hoe je dat toetst, en die zo is ontsloten dat een developer of agent hem direct in een project kan gebruiken.

## 2. De drie lagen

De keuze tussen skill en MCP-server is minder bepalend dan de scheiding in drie lagen: de **inhoud**, de **ontsluiting** en de **werkwijze**. Of het geheel onderhoudbaar blijft, hangt vooral af van laag 1.

```mermaid
flowchart TB
    subgraph L3["Laag 3: Werkwijze"]
        S["Skill(s): zo ontwerp je een MijnServices-component,<br/>zo pas je een standaard toe"]
    end
    subgraph L2["Laag 2: Ontsluiting"]
        M["MCP-server (dun): zoeken, ophalen, versies"]
        R["Referentiebestanden bij de skill"]
    end
    subgraph L1["Laag 1: Bron (git-repo)"]
        C["Catalogus van standaarden<br/>(metadata + versie)"]
        Q["Requirements per standaard<br/>(YAML, acceptatiecriteria, testmethoden)"]
        P["Patronen en keuzes"]
    end
    S -- verwijst naar --> M
    S -- verwijst naar --> R
    M -- genereert uit --> L1
    R -- genereert uit --> L1
    X["Externe bronnen<br/>(Logius, VNG, NL Design System, ...)"] -. verwijzen, niet kopiëren .-> C
```

Het beheerrisico is dezelfde inhoud op meerdere plekken. Daarom wordt alleen laag 1 met de hand bewerkt; laag 2 en 3 worden eruit gegenereerd of verwijzen ernaar.

## 3. Ontsluiting voor AI-projecten

### 3.1 Wat is het verschil

| | Skill | MCP-server | Combinatie |
|---|---|---|---|
| Wat | Map met `SKILL.md`, eventueel scripts en referenties ([specificatie](https://agentskills.io/specification)) | Server met *prompts*, *resources* en *tools* ([specificatie](https://modelcontextprotocol.io/specification/2025-11-25/server)) | Kleine skill die naar de MCP-server verwijst |
| Infrastructuur | Geen | Hosting, authenticatie, beheer | Hosting |
| Versie in het project | Ligt vast in het project, herleidbaar | Live; versie moet in de aanroep zitten | Skill vastgepind, inhoud via versie-adres |
| Zoeken in een grote bron | Beperkt | Goed | Goed |
| Risico | Verouderde inhoud als niemand bijwerkt | Herleidbaarheid, beschikbaarheid, contextgebruik door tool-beschrijvingen | Beide, maar kleiner |

Een vaak gebruikte indeling in secundaire bronnen is: MCP regelt de koppeling met systemen, skills leggen gedrag en werkwijze vast. Skills en MCP vallen allebei onder de Agentic AI Foundation. Zie de [briefing](briefing-gedeelde-bron-mijnservices.md#3-begrippen) voor bronnen.

### 3.2 Aanbeveling: gefaseerd

Dit is een analyse, geen vaststaand feit. Omdat de inhoud openbaar is, werkt een statische start al goed.

```mermaid
flowchart LR
    F1["Fase 1<br/>Repo + metadata + requirements-YAML<br/>+ kleine skill-set met referenties<br/>(geen hosting)"]
    F2["Fase 2<br/>Dunne MCP-server:<br/>zoeken, ophalen, versies,<br/>requirements voor een selectie"]
    F3["Fase 3 (optioneel)<br/>Verpakken als Agent Plugin<br/>(skills + MCP-configuratie)"]
    F1 -- "als zoeken of actualiteit<br/>een knelpunt blijkt" --> F2 --> F3
```

- **Fase 1** levert direct waarde zonder beheerlast: een project pint een versie van de repo vast (tag), de skill vertelt de agent hoe die te gebruiken.
- **Fase 2** voegt toe wat een skill slecht kan: doorzoeken van een grote bron en het opleveren van de requirements voor een gekozen set standaarden.
- Beide worden vanuit dezelfde repo en pipeline gebouwd, zodat er geen tweede bron ontstaat.

### 3.3 Schets van de MCP-opzet (voorstel, niet gebouwd)

Een **dunne** server: een paar generieke tools, zodat de server niet verandert als er inhoud bijkomt.

| Primitief | Naam (voorlopig) | Doel |
|---|---|---|
| Tool | `zoek` | Zoek in de catalogus en requirements (trefwoord, filter op type of onderwerp) |
| Tool | `haal_document` | Haal één document of requirement op, op ID en versie |
| Tool | `toon_versies` | Welke versies bestaan er van een standaard of document |
| Tool | `requirements_voor` | Lever de requirements en testmethoden voor een selectie standaarden met versie (zie hoofdstuk 6) |
| Resource | `mijnservices://standaard/{id}@{versie}` | Adresseerbare inhoud, met versie in het adres voor herleidbaarheid |

Aandachtspunten uit de briefing: de tool-beschrijvingen nemen ruimte in de context van de agent in (houd ze kort), en bij hosting door een organisatie spelen beschikbaarheid en beveiliging (bijvoorbeeld BIO2) mee. Omdat de inhoud openbaar is, is authenticatie voor lezen niet nodig.

### 3.4 Bruikbaarheid in AI-projecten

Wat een project er concreet mee doet:

1. Het project legt in een `standaarden.yaml` vast welke standaarden en versies gelden (hoofdstuk 6).
2. `AGENTS.md` of `CLAUDE.md` van het project verwijst naar de skill en naar dat manifest.
3. De agent haalt bij een ontwerpvraag de relevante standaard en requirements op, en gebruikt de testmethoden om het resultaat te controleren.
4. CI draait dezelfde testmethoden, zodat naleving niet afhangt van wat een agent onthoudt.

**Waarom dit werkt voor agents:** de agent hoeft de standaarden niet uit zijn hoofd te kennen; hij krijgt de geldende versie met herleidbare bron. Het blijft een hulpmiddel: de eindverantwoordelijkheid voor naleving ligt bij het team, en de bron zegt altijd welke inhoud niet zelf bij de oorspronkelijke bron is gelezen.

## 4. Catalogus van standaarden

De velden volgen het register van normatieve bronnen van [`pinkroccade/nl-portal`](https://github.com/pinkroccade/nl-portal/blob/main/site/compliance/normatieve-bronnen.md) (ID, bron, versie, raadpleegdatum, hoe gelezen), aangevuld met *type* en *status*.

**Type:** F = functioneel, N = niet-functioneel, I = implementatie/connectiviteit.
**Status:** *FS* = vermeld op de lijst "pas toe of leg uit" van het Forum Standaardisatie (stand van raadpleging, zie hieronder); *kader* = geen FS-standaard maar wel leidend in de referentieprojecten.

**Geverifieerd** betekent: de pagina van de bron is op 2026-12-08 geraadpleegd en de genoemde gegevens staan erin (een deel van de pagina's werd afgekapt; per rij staat wat niet is gelezen). **Overgenomen** betekent: gegeven komt uit een referentierepo en is niet bij de bron nagelopen.

| ID | Standaard | Versie | Type | Status | Toegepast in | Verificatie |
|---|---|---|---|---|---|---|
| `N-NLGOV-OAUTH-1.1.0` | [NL GOV Assurance profile for OAuth 2.0](https://gitdocumentatie.logius.nl/publicatie/api/oauth/v1.1.0/) | 1.1.0, definitief 2024-12-03 | N | FS (lijst noemt versie 1.1; of 1.1.0 erop staat is niet bevestigd) | nl-portal: BFF met `private_key_jwt` | Geverifieerd: metadata en hoofdstuk 2 t/m 5. Hoofdstuk 3 t/m 6 niet letterlijk gelezen |
| `N-NLGOV-CLOUDEVENTS-1.1` | [NL GOV profile for CloudEvents](https://gitdocumentatie.logius.nl/publicatie/notificatieservices/cloudevents-nl/1.1/) | 1.1, definitief 2026-03-17 | F/I | FS (lijst noemt versie 1.1) | geboorteaangifte-api: *optioneel*, gegevensarm event, nog niet getoetst | Geverifieerd: metadata en extra regels voor `id`, `source`, `type`, `time`, `datacontenttype`. Rest (o.a. `dataref`, volgorde) niet letterlijk gelezen |
| `N-NLAPI-2.2.1` | [NLGov REST API Design Rules](https://gitdocumentatie.logius.nl/publicatie/api/adr/2.2.1/) | 2.2.1, definitief 2026-06-18 | F | FS (lijst noemt 2.2; het nl-portal-register zegt dat 2.2 daar nog niet op stond, dus controleer de actuele stand) | geboorteaangifte-api: linter in CI; nl-portal: toetspunt voor REST | Geverifieerd: metadata, bijlage over Spectral-linterconfiguratie. Of GraphQL erin voorkomt: niet vastgesteld |
| `N-OAS-3.0` | OpenAPI Specification | 3.0 (FS-lijst), 3.0.3 in gebruik | F | FS | geboorteaangifte-api: Redocly `lint` in CI | Geverifieerd: vermelding op FS-lijst. Spec zelf niet geraadpleegd |
| `N-FS-PTOLU` | [Forum Standaardisatie, pas toe of leg uit](https://www.forumstandaardisatie.nl/open-standaarden) | Lijst, stand 2026-12-08 | N | kader | nl-portal: principe P-09 | Geverifieerd: de lijst staat op `/open-standaarden/verplicht`. Wanneer hij is bijgewerkt: niet vastgesteld |
| `N-BIO2-1.3` | [Baseline Informatiebeveiliging Overheid (BIO2)](https://www.bio-overheid.nl/) | 1.3 (nieuwsbericht: Staatscourant 2026-03-05; nl-portal noemt 2026-01-09 definitief) | N | kader | nl-portal: principes P-03 t/m P-08 | Deels geverifieerd: homepage en nieuwsbericht. De BIO2-tekst zelf niet; ISO 27002-uitgave niet vermeld op de pagina |
| `N-ASVS-5.0` | [OWASP ASVS](https://github.com/OWASP/ASVS/tree/v5.0.0_release/5.0/en) | 5.0.0 | N | kader | nl-portal: level 2 als basis, afgedwongen met ArchUnit en tests | Overgenomen uit het nl-portal-register |
| `N-RFC-9700` | [RFC 9700, OAuth 2.0 Security BCP](https://www.rfc-editor.org/rfc/rfc9700) | RFC 9700 (2025-01) | N | kader | nl-portal: basis waar het NLGov-profiel niets specifiekers zegt | Overgenomen |
| `N-WCAG-2.2` | [WCAG](https://www.w3.org/TR/WCAG22/) / EN 301 549 | WCAG 2.2; de FS-lijst noemt "EN 301 549 met WCAG 2.1" | N | FS (als "Digitoegankelijk") | nl-portal: niveau AA | Deels geverifieerd: FS-vermelding. WCAG-pagina niet geraadpleegd |
| `N-CG-5LAGEN` | Common Ground 5-lagenmodel | Geen versienummer | F/N | kader | nl-portal: lagenregels in ArchUnit | Overgenomen; het externe model is niet opnieuw geraadpleegd |
| `N-AVG-2016` | [AVG (Verordening 2016/679)](https://eur-lex.europa.eu/eli/reg/2016/679/oj) | Geconsolideerde tekst | N | wet | nl-portal: dataminimalisatie (art. 5, 25) | Overgenomen; niet tegen de tekst gecontroleerd |
| `N-NLDS` | NL Design System | Per component | F | kader | nl-portal: design-system-first, thema via design tokens | Overgenomen; bron niet geraadpleegd |
| `N-ZGW` | ZGW API-standaarden (VNG): Zaken, Catalogi, Documenten, Besluiten, Taken | Per API | F | kader | nl-portal: integratiemodules | Overgenomen; versies niet vastgesteld |
| `N-BRP-LO` | Logisch ontwerp BRP (RvIG) en Haal Centraal BRP | 2026.Q3 (geboorteaangifte-api) | F | kader | geboorteaangifte-api: veldkeuze via `x-brp-rubriek`; nl-portal: Haal Centraal-modules | Overgenomen |
| `N-SUPPLY-SBOM` | CycloneDX-SBOM, cosign-ondertekening, afhankelijkheidsscans | Niet vastgesteld | N | kader | nl-portal: principe P-04, CI | Overgenomen |

### Nog te onderzoeken

Nog niet opgenomen, omdat ik ze niet kon vinden of controleren. "Niet gevonden" betekent hier: niet in de bestanden die zijn doorzocht, geen bewijs dat het niet bestaat.

| Onderwerp | Reden |
|---|---|
| Notificaties API (Open Notificaties) | Niet gevonden in nl-portal; relatie met het CloudEvents-profiel is niet bevestigd |
| Digikoppeling | Niet gevonden |
| FSC/NLX | Vooral een connectiviteitsvraagstuk en implementatie. Alleen requirements die de applicatie raken horen in de catalogus |
| NIS2 / Cyberbeveiligingswet | In nl-portal alleen genoemd als open vraag |
| GEMMA en NORA, eIDAS en DigiD | Wel in nl-portal genoemd, niet bij de bron geraadpleegd |
| Open Klant, Open Product, Objecten API | Versies en status niet vastgesteld |
| Bestaande MCP-servers of skills voor NL Design System en de VNG-API's | Niet onderzocht (open vraag 4 uit de briefing) |

## 5. Van standaard naar requirements

Een standaard is pas bruikbaar in een project als hij vertaald is naar eisen met een manier om ze te toetsen. Per standaard staat in laag 1 een bestand met requirements. Elke requirement heeft:

- een **ID** en een korte **tekst**;
- het **bron-ID** uit de catalogus, met de plek in de bron;
- een **acceptatiecriterium**;
- een of meer **testmethoden**: een linter, een architectuurtest, een CI-script of een handmatige review;
- waar mogelijk een **verwijzing naar een bestaand voorbeeld** in een referentieproject, vastgepind op een tag of commit.

Dit sluit aan op de keten die `nl-portal` al toepast: bron, eis, guardrail of check, bewijs, besluit.

**Voorbeeld (illustratief, niet vastgesteld):**

```yaml
standaard: N-NLGOV-OAUTH-1.1.0
requirements:
  - id: R-OAUTH-001
    tekst: Een vertrouwelijke client authenticeert bij het token-endpoint met private_key_jwt.
    bron: "N-NLGOV-OAUTH-1.1.0 §2.1.1"
    acceptatiecriterium: Er is geen client_secret geconfigureerd en de login slaagt met een JWT-assertion.
    testmethode:
      - type: integratietest
        omschrijving: Inloggen met de eigen sleutel van de client
    voorbeeld: "pinkroccade/nl-portal, TenantClientRegistraties en InloggenTest (vastpinnen op tag)"
    verificatie: bron geverifieerd (hoofdstuk 2); voorbeeld overgenomen
  - id: R-OAUTH-002
    tekst: De state-parameter bevat minimaal 128 bits entropie.
    bron: "N-NLGOV-OAUTH-1.1.0 §2.3.1"
    acceptatiecriterium: Gegenereerde state-waarden zijn minimaal 128 bits willekeurig.
    testmethode:
      - type: handmatige-review
        omschrijving: Controleer de state-generatie in de gekozen OAuth-bibliotheek
```

```yaml
standaard: N-NLAPI-2.2.1
requirements:
  - id: R-API-001
    tekst: De OpenAPI-specificatie voldoet aan de NLGov REST API Design Rules.
    bron: "N-NLAPI-2.2.1"
    acceptatiecriterium: De linter meldt geen fouten van niveau error.
    testmethode:
      - type: linter
        omschrijving: API Design Rules-linter (Spectral-regelset volgens bijlage A van de standaard) in CI
    voorbeeld: "pinkroccade/geboorteaangifte-api, workflow api-design-rules.yml (nog niet blokkerend)"
```

**Principe voor testmethoden:** verwijs naar bestaande checks (bijvoorbeeld de linter van Logius of Redocly) en schrijf alleen eigen checks waar niets bestaat. Wat een upstream-linter precies controleert, wordt bij de bron gecontroleerd voordat het hier wordt opgeschreven.

**Implementatiestandaarden** (zoals FSC/NLX) krijgen alleen requirements waar ze de applicatie raken.

## 6. Een nieuw MijnServices-project

```mermaid
flowchart TD
    A["1. Project start"] --> B["2. Kies standaarden en versies<br/>uit de catalogus"]
    B --> C["3. Leg vast in standaarden.yaml<br/>(manifest in het project)"]
    C --> D["4. Haal requirements op<br/>(skill + MCP-tool requirements_voor,<br/>of vanuit de vastgepinde repo)"]
    D --> E["5. Zet requirements in de backlog<br/>en in een compliance-matrix"]
    E --> F["6. Ontwerp en bouw<br/>(agent en team gebruiken de<br/>geldende standaard)"]
    F --> G["7. Toets met de testmethoden<br/>(CI: linters, architectuurtests, scripts)"]
    G --> H{"Voldoet het?"}
    H -- nee --> F
    H -- ja --> I["8. Leg bewijs en afwijkingen vast<br/>(afwijking = besluit met onderbouwing)"]
    I -. nieuwe versie standaard .-> B
```

**Voorbeeld van een manifest (voorstel):**

```yaml
# standaarden.yaml in het project
bron: pinkroccade/mijnservices-dev-guide
versie: v0.1.0   # vastgepinde tag, zodat herleidbaar is welke versie is gebruikt
standaarden:
  - id: N-NLGOV-OAUTH-1.1.0
  - id: N-NLAPI-2.2.1
  - id: N-OAS-3.0
  - id: N-WCAG-2.2
afwijkingen:
  - id: N-WCAG-2.2
    besluit: ADR-0007   # waarom hier bewust anders
```

Uit dit manifest volgt:

- welke requirements en testmethoden voor dit project gelden;
- welke CI-checks aan moeten staan;
- welke versies er zijn gebruikt, zodat een ontwerp later herleidbaar is.

Dit stroomschema en manifest zijn een voorstel. Er is nog geen tooling gebouwd.

## 7. Beheer, eigenaarschap en open vragen

**Wat beheer eenvoudig houdt** (uit de briefing):

1. Eén bron, één plek om te bewerken, met wijzigingen via pull requests en review.
2. Verplichte metadata per document: bron-URL, versie of datum, status, eigenaar en hoe de bron is gelezen. CI kan controleren of links nog werken en documenten niet verouderd zijn.
3. Verwijzen in plaats van kopiëren naar wat elders al wordt beheerd. Deze repo voegt alleen toe: keuzes, requirements en patronen.
4. Ontsluiting genereren (skill-referenties, MCP-resource-index) uit laag 1.
5. Een dunne MCP-server.

**Eigenaarschap (voorstel):** deze repo is laag 1. Per onderwerp wordt een verantwoordelijke aangewezen, bij voorkeur vanuit de VNG-community. Voorlopig is de eigenaar van elke standaard **nog te bepalen**.

**Open vragen:**

| # | Vraag |
|---|---|
| 1 | Welke agents en IDE's gebruiken de developers? Dat bepaalt of skills, MCP of beide worden ondersteund. |
| 2 | Wie is eigenaar van laag 1 en van elk onderwerp? Zonder eigenaar veroudert de bron. |
| 3 | Bestaan er al MCP-servers of skills voor NL Design System en de VNG-API's? Niet onderzocht. |
| 4 | Hoe zorgen we dat de catalogus actueel blijft, bijvoorbeeld met een periodieke controle van versies tegen de bron? |
| 5 | Welke standaarden uit "nog te onderzoeken" horen in de eerste versie van de catalogus? |

## Verantwoording

- **Geverifieerd op 2026-12-08** door de betreffende pagina's te raadplegen: NL GOV Assurance profile for OAuth 2.0 v1.1.0, NL GOV profile for CloudEvents 1.1, NLGov REST API Design Rules 2.2.1, de homepage van de BIO en de lijst "pas toe of leg uit" van het Forum Standaardisatie. Bij de eerste drie is een deel van de pagina niet letterlijk gelezen; per rij in de catalogus staat welk deel.
- **Niet geverifieerd:** de normteksten van BIO2, ASVS, WCAG, AVG en RFC 9700, de ZGW- en Haal Centraal-specificaties, en NL Design System. Die gegevens zijn overgenomen uit referentierepo's, die zelf aangeven een deel van hun bronnen niet rechtstreeks te hebben gelezen.
- **Afwijkingen tussen bronnen:** de FS-lijst noemt NLGov API Design Rules 2.2 en OAuth-profiel 1.1; het nl-portal-register zegt dat 2.2 daar nog niet op stond. BIO2 1.3: de bio-overheid.nl-nieuwsbrief noemt 2026-03-05 (Staatscourant), het nl-portal-register 2026-01-09. Controleer dit voor gebruik.
- **Analyse:** de indeling in drie lagen, de gefaseerde aanbeveling, de MCP-schets, het requirements-formaat en het manifest zijn een redenering en voorstel, geen vastgestelde norm.
- **Referentieprojecten** (publiek): [`pinkroccade/nl-portal`](https://github.com/pinkroccade/nl-portal) en [`pinkroccade/geboorteaangifte-api`](https://github.com/pinkroccade/geboorteaangifte-api). Voorbeelden moeten in een volgende versie naar een vaste tag of commit linken.

## Bronnen

- [MCP-specificatie, Server overview](https://modelcontextprotocol.io/specification/2025-11-25/server)
- [Agent Skills, specificatie](https://agentskills.io/specification)
- [AAIF: From skills and tools to portable agent plugins](https://aaif.io/blog/from-skills-and-tools-to-portable-agent-plugins)
- [NL GOV Assurance profile for OAuth 2.0 v1.1.0](https://gitdocumentatie.logius.nl/publicatie/api/oauth/v1.1.0/)
- [NL GOV profile for CloudEvents 1.1](https://gitdocumentatie.logius.nl/publicatie/notificatieservices/cloudevents-nl/1.1/)
- [NLGov REST API Design Rules 2.2.1](https://gitdocumentatie.logius.nl/publicatie/api/adr/2.2.1/)
- [Baseline Informatiebeveiliging Overheid](https://www.bio-overheid.nl/)
- [Forum Standaardisatie, open standaarden](https://www.forumstandaardisatie.nl/open-standaarden)
- [Normatieve bronnen van nl-portal](https://github.com/pinkroccade/nl-portal/blob/main/site/compliance/normatieve-bronnen.md)
- [Standaarden-toetsing van geboorteaangifte-api](https://github.com/pinkroccade/geboorteaangifte-api/blob/main/STANDARDS.md)
