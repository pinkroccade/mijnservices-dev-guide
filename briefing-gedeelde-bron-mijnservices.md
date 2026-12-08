# Briefing: gedeelde kennisbron voor MijnServices-componenten

| | |
|---|---|
| Datum | 8 december 2026 |
| Status | Concept, ter bespreking |
| Onderwerp | Hoe ontsluit je een gezamenlijke bron van API's, standaarden, regels en patronen (NL-Portal / MijnServices) voor developers van verschillende systemen? |
| Opsteller | Jarich, met analyse door Claude |

## 1. Aanleiding

Binnen de architectuur van NL-Portal en de MijnServices-componenten komen veel API's, bronnen, regels, standaarden en specificaties samen. Het voorstel is om daar één gezamenlijke bron van te maken. Developers van verschillende systemen moeten die bron kunnen gebruiken bij:

- het ontwerpen van software;
- het uitdenken van de architectuur;
- het opzetten van frontend-ontwerpen;
- het toepassen van de relevante patronen.

Twee mogelijke vormen liggen op tafel: een **skill (of skill-set)** en een **MCP-server** die in een project wordt gekoppeld en de verbinding met de bron onderhoudt.

## 2. Kernpunt

De keuze tussen skill en MCP is minder bepalend dan de scheiding tussen drie lagen: de **inhoud**, de **ontsluiting** en de **werkwijze**. Of het geheel onderhoudbaar blijft, hangt vooral af van laag 1: is er één plek waar de inhoud wordt beheerd?

## 3. Begrippen

| Mechanisme | Wat het is | Bron |
|---|---|---|
| MCP (Model Context Protocol) | Open protocol waarmee een agent een externe server aanspreekt. Een server biedt *prompts* (templates of instructies), *resources* (inhoud als context) en *tools* (functies die het model aanroept). | [MCP-specificatie, Server overview](https://modelcontextprotocol.io/specification/2025-11-25/server) |
| Agent Skill | Map met een `SKILL.md`, eventueel met scripts, referenties en assets. Bevat instructies voor een bepaalde taak. | [agentskills.io/specification](https://agentskills.io/specification) |
| Agent Plugin | Pakketformaat dat skills en MCP-serverconfiguratie kan bundelen. | [AAIF: From skills and tools to portable agent plugins](https://aaif.io/blog/from-skills-and-tools-to-portable-agent-plugins) |

Status van de standaarden: Agent Skills en MCP vallen allebei onder de Agentic AI Foundation (Linux Foundation) ([Google Open Source Blog, 11-11-2026](https://opensource.googleblog.com/2026/11/scaling-ai-agents-open-standards-mcp-aaif.html)). De MCP-community onderzoekt met "Skills over MCP" hoe skills via MCP verspreid kunnen worden (bron: AAIF, zie boven).

Een gangbare indeling in secundaire bronnen: MCP regelt de koppeling met systemen, skills leggen gedrag en werkwijze vast ([Analytics Vidhya, 2026](https://www.analyticsvidhya.com/blog/2026/04/mcp-vs-agent-skills/)).

## 4. Drie lagen

| Laag | Inhoud | Mogelijke vorm |
|---|---|---|
| 1. Bron | API-specs, standaarden, regels, patronen, wetgeving | Eén git-repo met markdown en OpenAPI; per document metadata (herkomst, versie, juridische grondslag, status, eigenaar) |
| 2. Ontsluiting | Zoeken en ophalen vanuit de agent | MCP-server (resources en tools), of referentiebestanden die met een skill worden meegeleverd |
| 3. Werkwijze | Bijv. "zo ontwerp je een MijnServices-component", "zo pas je NL Design System toe" | Skill(s) die naar laag 1 verwijzen en de inhoud niet kopiëren |

**Het beheerrisico:** dezelfde inhoud die op meerdere plekken staat (in een skill, een wiki en een MCP-server). Als alleen laag 1 wordt bewerkt, kunnen laag 2 en 3 daaruit gegenereerd worden of ernaar verwijzen.

## 5. Opties en afwegingen

### 5.1 MCP-server (centraal, live)

Kenmerken:
- iedereen krijgt direct de actuele versie, zonder dat projecten iets hoeven bij te werken;
- je kunt doorzoeken wat met de hand niet te doen is, zoals "welke API levert X" of "welke regel geldt voor Y";
- inhoud kan rechtstreeks bij de oorspronkelijke bron worden opgehaald (VNG/ZGW-specs, NL Design System), zonder kopieën te bewaren.

Aandachtspunten:
- de server moet gehost worden en heeft authenticatie, beschikbaarheid en beheer nodig; bij intern hosten speelt BIO 2/CBW mee;
- **herleidbaarheid**: als de bron verandert, is achteraf lastig te zien welke versie een ontwerp heeft gebruikt; versies in de resource-URI's opnemen ondervangt dat deels;
- de beschrijvingen van tools nemen ruimte in de context van de agent in.

### 5.2 Skill(s) (verpakt, per project)

Kenmerken:
- geen infrastructuur nodig;
- de versie ligt vast in het project, dus terug te halen welke versie gebruikt is;
- werkt in andere agents die de standaard ondersteunen;
- verspreiding kan via een (lokale) plugin-marketplace.

Aandachtspunten:
- wie niet bijwerkt, krijgt verouderde inhoud;
- bij een grote bron worden de skills zwaar, tenzij ze alleen een samenvatting met verwijzingen bevatten.

### 5.3 Combinatie

- Een kleine skill-set beschrijft de werkwijze en verwijst naar de bron via de MCP-server.
- De MCP-server ontsluit laag 1 met versies.
- Beide worden vanuit dezelfde repo en pipeline gebouwd.
- Verpakking eventueel als Agent Plugin (skills + MCP-configuratie in één pakket).

## 6. Wat beheer eenvoudig houdt (los van de vorm)

1. **Eén bron, één plek om te bewerken.** Wijzigingen lopen via pull requests en reviews, zoals bij code.
2. **Verplichte metadata per document**: bron-URL, versie of datum, status en eigenaar. Dat maakt herleidbaarheid mogelijk en laat de CI controleren of links nog werken en of documenten verouderd zijn.
3. **Wat elders al wordt beheerd, verwijzen in plaats van kopiëren.** Specs van VNG, Haal Centraal en NL Design System hebben al een eigenaar. De gedeelde bron voegt alleen het Pink-specifieke deel toe: keuzes, mapping en patronen.
4. **Ontsluiting genereren, niet met de hand bijhouden.** Bijvoorbeeld met een mise-task die de skill-referenties en de MCP-resource-index opbouwt uit laag 1.
5. **Een dunne MCP-server.** Een paar generieke tools (zoeken, document ophalen, versies tonen) in plaats van één tool per onderwerp. Dan hoeft de server niet aangepast te worden als er inhoud bijkomt.

## 7. Open vragen

| # | Vraag | Waarom het uitmaakt |
|---|---|---|
| 1 | Welke agents en IDE's gebruiken de developers van de andere systemen? | Bepaalt of MCP, skills of beide ondersteund worden. |
| 2 | Is de inhoud openbaar of (deels) vertrouwelijk? | Openbaar maakt een statische opzet mogelijk (git + skills). Vertrouwelijk vraagt om authenticatie, en dan ligt een gehoste MCP-server meer voor de hand. |
| 3 | Wie wordt eigenaar van laag 1, en is er per onderwerp één verantwoordelijke? | Zonder eigenaarschap veroudert de bron, welke ontsluiting je ook kiest. |
| 4 | Bestaan er al MCP-servers of skills voor NL Design System of de VNG-API's? | Bepaalt hoeveel er zelf gebouwd moet worden. **Niet onderzocht.** |

## 8. Verantwoording

- **Geverifieerd:** de definities van de MCP-serverprimitieven (MCP-specificatie), de structuur van een Agent Skill, en de status van beide standaarden bij de AAIF en de Agent Plugins-specificatie (bronnen hieronder).
- **Niet geverifieerd:** of er bestaande MCP-servers of skills zijn voor NL Design System, VNG/ZGW of Haal Centraal; welke tools de beoogde developers gebruiken.
- **Analyse:** de indeling in drie lagen en de afwegingen in paragraaf 5 en 6 zijn een redenering, geen vastgestelde standaard of norm.

## 9. Bronnen

- Model Context Protocol, *Specification: Server overview* (2025-11-25), https://modelcontextprotocol.io/specification/2025-11-25/server
- Agent Skills, *Specification*, https://agentskills.io/specification
- Agentic AI Foundation, *From skills and tools to portable agent plugins*, https://aaif.io/blog/from-skills-and-tools-to-portable-agent-plugins
- Google Open Source Blog, *Scaling AI agents with open standards: MCP and Agent Skills joining the AAIF* (11-11-2026), https://opensource.googleblog.com/2026/11/scaling-ai-agents-open-standards-mcp-aaif.html
- Analytics Vidhya, *MCP vs Agent Skills* (april 2026), https://www.analyticsvidhya.com/blog/2026/04/mcp-vs-agent-skills/ (secundaire bron)
