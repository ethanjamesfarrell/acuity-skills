<p align="center">
  <a href="https://acuity.institute/"><img src="assets/acuity.png" width="88" alt="Acuity.Institute"></a>
</p>

<h1 align="center">Acuity.Institute Skills</h1>

<p align="center"><em>Create pathways to wisdom</em></p>
<p align="center">
  <a href="https://acuity.institute/">Acuity.Institute</a> ·
  <a href="https://acuity.institute/library/">Open Library</a> ·
  <a href="https://lumennous.acuity.institute/">LumenNous</a> ·
  <a href="https://lumenharmony.acuity.institute/">LumenHarmony</a> ·
  <a href="https://myaeon.acuity.institute/">myAeon</a>
</p>

Acuity.Institute brings together the study of wisdom traditions, contemplative practice and personal reflection. A question might begin with a passage in a book, take shape in a conversation and become part of a daily practice.

This marketplace brings the Institute’s work into the AI assistants you already use. A **skill** guides your assistant through a particular task. A **Model Context Protocol (MCP) connection** lets it use tools and resources from an Acuity service.

## Explore the marketplace

| Institute activity | Focus | Marketplace availability |
| --- | --- | --- |
| [Acuity Open Library](https://acuity.institute/library/) | Discover original sources, compare editions and build reading paths | [Library Librarian](#library-librarian) · available now |
| [Acuity Sacred Texts](#acuity-sacred-texts) | Find and cite primary passages across wisdom traditions | Standalone skill and MCP plugin · Acuity sign-in for retrieval |
| [Acuity.Institute Discovery](#acuityinstitute-discovery) | Trace quotations, compare sources and plan readings across the Open Library and Sacred Texts | Standalone skill and plugin with both MCP connections |
| [LumenNous](https://lumennous.acuity.institute/) | Prayer, meditation, guided practice and sacred listening | [LumenNous](#lumennous) · standalone skill available |
| [LumenHarmony](https://lumenharmony.acuity.institute/) | Recorded meditation, prayer, LumenHz and custom MP3 sessions | [LumenHarmony](#lumenharmony) · skill and MCP plugin |
| [myAeon](https://myaeon.acuity.institute/) | Explore the solar system and personal birth charts through reflective astrology | [myAeon](#myaeon) · standalone skill available |
| [Acuity.One](https://acuity.institute/) | Connect research, study and personal knowledge across the Institute’s member tools | Integration planned |

Choose a specialist skill for a single collection or Discovery for research across both text collections. Discovery includes its own source guides.

## Get started

The [skills directory](skills/) contains all six standalone skills. Each folder includes its `SKILL.md` and supporting files.

List the skills from any terminal:

```sh
npx skills add ethanjamesfarrell/acuity-skills --list
```

Install a specific skill by name. For example:

```sh
npx skills add ethanjamesfarrell/acuity-skills --skill myaeon
```

For a local checkout, use `.` in place of `ethanjamesfarrell/acuity-skills`. For a manual install, copy the complete folder under `skills/` into your assistant’s skills directory. Standalone installs use your assistant’s MCP settings for any service connections. The Codex and Claude Code plugin instructions below cover bundled connections.

## Library Librarian

[Skill guide](skills/library-librarian/SKILL.md) · Version 0.3.0 · [Standalone ZIP](dist/library-librarian.zip) · [Library MCP setup](https://acuity.institute/library/mcp/)

The Librarian helps you move from a question to a source you can read for yourself. Try asking about a tradition or a specific text.

> I’m new to Stoicism. Find three short readings in the Library and tell me where to start.

> Compare two translations of the Tao Te Ching. Show a short passage from each and link me to both editions.

The Library and its MCP are **free, always**. No Acuity account or subscription is required. For each extract, the Librarian includes the author and translator where known, a passage reference and a link to the edition card for rights review. Source terms apply.

### Install the Librarian

> Install the Acuity Library Librarian from this folder for my project. Use the plugin with its read-only MCP connection if supported. Otherwise install the library-librarian skill with npx skills and help me connect the Library server. Check for an existing installation first and verify access with get_library_stats.

<details>
<summary>Terminal commands and manual MCP setup</summary>

Run these commands from the marketplace folder. Choose one installation route.

#### Standalone skill for Codex

```sh
npx skills add . --skill library-librarian -a codex
```

The standalone skill includes its reference guides. To enable live passage retrieval, add the server below in your assistant's MCP settings.

#### Codex plugin

```sh
codex plugin marketplace add .
codex plugin add acuity-library-librarian@acuity-skills
```

#### Claude Code plugin

Run these commands inside Claude Code.

```text
/plugin marketplace add .
/plugin install acuity-library-librarian@acuity-skills
```

#### Connect and verify

Both plugin packages include the connection settings. For manual setup, use the name `acuity-library`, Streamable HTTP and no authentication.

```text
https://library-mcp.acuity.institute/mcp
```

Start a new conversation and ask the assistant to call `get_library_stats`, then find an edition of Epictetus and show a short attributed passage. If a work has no indexed text, the Librarian can still point you to its Library card.

</details>

## Acuity Sacred Texts

[Skill guide](skills/acuity-sacred-texts/SKILL.md) · Version 1.1.0 · [Standalone ZIP](dist/sacred-texts.zip)

Search the Sacred Texts archive by meaning or exact wording. Read passages in context, compare traditions and follow citations to the source edition.

> Find passages about stillness in two wisdom traditions. Give me the source and enough context to understand each one.

### Install Acuity Sacred Texts

Install the skill with `npx skills add . --skill acuity-sacred-texts -a codex` or extract the ZIP into your assistant’s skills directory, keeping the `acuity-sacred-texts` folder intact.

For the bundled connection, add this marketplace once. Run `codex plugin add acuity-sacred-texts@acuity-skills` in the terminal or `/plugin install acuity-sacred-texts@acuity-skills` in Claude Code. Sign in with Acuity.Auth when prompted. Ask your assistant to call `list_traditions` to verify the connection.

## Acuity.Institute Discovery

[Skill guide](skills/discovery/SKILL.md) · Version 1.1.0 · [Standalone ZIP](dist/discovery.zip)

Start with a remembered line, a difficult idea or a tradition you want to explore. Discovery uses the Open Library to find editions and downloads, and Sacred Texts to retrieve and compare passages. The Open Library connection is public. The Sacred Texts connection uses Acuity sign-in.

> Build a seven-day reading pathway on attention. Give me ten minutes of source reading and one question each day.

### Install Discovery

Install the skill with `npx skills add . --skill discovery -a codex` or extract the ZIP into your assistant’s skills directory, keeping the `discovery` folder intact.

For both bundled connections, add this marketplace once. Run `codex plugin add acuity-institute-discovery@acuity-skills` in the terminal or `/plugin install acuity-institute-discovery@acuity-skills` in Claude Code. Ask your assistant to check `get_library_stats` and, after Acuity sign-in, `list_traditions`.

### Connect the text collections manually

Use Streamable HTTP. Add `sacred-texts` at `https://texts.acuity.institute/mcp` and complete browser sign-in. For Discovery, also add the public `acuity-library` connection described in [Library Librarian](#library-librarian). If your client needs help with Sacred Texts authorization, see the [connection guide](https://texts.acuity.institute/setup).

## LumenNous

[Skill guide](skills/lumennous/SKILL.md) · Version 0.2.0 · [Standalone ZIP](dist/lumennous.zip)

LumenNous offers quiet conversation and a way to explore contemplative ideas in your own language. Try asking a question or telling it how you would like to be accompanied.

> I want to stay close to my family and still say no. What does union without erasure mean here?

> Explain Embodied Coherence in everyday language. Leave out breath counting.

### Install LumenNous

For a standalone installation, extract the ZIP into your assistant’s skills directory, keeping the `lumennous` folder intact. Alternatively, run the following from this marketplace folder.

```sh
npx skills add . --skill lumennous -a codex
```

For a plugin installation, add this marketplace once using the instructions above. Then run `codex plugin add acuity-lumennous@acuity-skills` in the terminal or `/plugin install acuity-lumennous@acuity-skills` inside Claude Code.

On first setup, assistants with scheduling can offer a morning prayer, a short practice or a weekly insight. Fresh selections depend on access to LumenNous during scheduled runs. A reminder can open [Today](https://lumennous.acuity.institute/today) instead. The assistant checks your preferences and time zone before scheduling anything.

The package works offline for reflection and explanation. Daily selections, live library records, reviewed session retrieval and checks on original compositions require a connected LumenNous server. This release leaves automatic connection disabled. Once deployed, verify that `https://lumennous.acuity.institute/api/mcp` returns LumenNous discovery information before adding it as a Streamable HTTP server named `lumennous`. Test with `search_library` for “Sophia”.

## LumenHarmony

[Skill guide](skills/lumenharmony/SKILL.md) · Version 0.2.0 · [Standalone ZIP](dist/lumenharmony.zip)

Find a guided meditation, listen to a Prayer of Protection, explore credited LumenHz recordings or build a custom MP3 with MedBuilder. Compatible MCP Apps hosts can show a player in chat for first-party audio. Other hosts can link to the recording. LumenHz selections link to the soundboard and the original creator’s video.

> Find a short, secular meditation for winding down this evening.

> Help me choose a singing bowl recording and show me who made it.

> Build a ten-minute guided practice with a quiet ending and no background music.

### Install LumenHarmony

Add this marketplace once using the instructions above. Run `codex plugin add acuity-lumenharmony@acuity-skills` in the terminal or `/plugin install acuity-lumenharmony@acuity-skills` inside Claude Code. Both plugins include the MCP connection. Sign in with Acuity.Auth when prompted.

For the standalone skill, extract the ZIP into your assistant’s skills directory or run this command from the marketplace folder.

```sh
npx skills add . --skill lumenharmony -a codex
```

For manual setup, add `lumenharmony` as a Streamable HTTP server at `https://lumenharmony-production.up.railway.app/mcp`. Complete browser sign-in and ask your assistant to call `get_medbuilder_options` to verify the connection. See the [connection guide](skills/lumenharmony/references/setup-fallback.md) for public catalogue access and alternative setup.

## myAeon

[Skill guide](skills/myaeon/SKILL.md) · Version 0.3.0 · [Standalone ZIP](dist/myaeon.zip)

Explore sky positions, compare astrological traditions and work through a reflective chart reading. The package includes the reference guides, workflows and CLI helper.

From the marketplace folder, run `npx skills add . --skill myaeon -a codex` for the standalone skill. With the marketplace already added, run `codex plugin add acuity-myaeon@acuity-skills` or use `/plugin install acuity-myaeon@acuity-skills` in Claude Code.

At first setup, assistants that support scheduling can offer a daily sky reflection or a weekly reading. Fresh readings need a working connection during the scheduled run. A reminder to open [myAeon](https://myaeon.acuity.institute/app) is another option. Personal details need separate permission for recurring use.

Connects to `https://myaeon.acuity.institute/agent/mcp` with Acuity.Auth OAuth 2.1 (or `acy_` member API keys), including inline MCP Apps wheel snapshots and opt-in audio narration. See the [connection guide](skills/myaeon/references/api-and-handoff.md) for MCP and CLI setup.

## Adding another skill

Put each standalone skill and its supporting files under `skills/<skill-name>/`. If it also ships as a plugin, keep a matching copy in that plugin’s `skills/` directory so the plugin installs independently. Put client-specific manifests under `plugins/<plugin-name>/` and register them in the [Codex catalogue](.agents/plugins/marketplace.json) and [Claude Code catalogue](.claude-plugin/marketplace.json) as applicable. When a skill changes, update its plugin copy and any standalone ZIP, then verify discovery with `npx skills add . --list`.

Keep credentials, private publishing tools and editorial records outside this collection.
