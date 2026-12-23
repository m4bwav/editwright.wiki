<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `ew.py` 0.6.3, printed from the tool's own help.

| command | what it does |
|---|---|
| [`intake`](#intake) | snapshot and hash the source, write clean.md and cleanup-log.md |
| [`check`](#check) | confirm the source and its snapshot are unchanged (exit 1 if not) |
| [`show`](#show) | print numbered paragraphs of clean.md |
| [`ripple`](#ripple) | list paragraphs that may still state a fact the author changed |
| [`chunk`](#chunk) | split clean.md into chunks of whole paragraphs for long manuscripts |
| [`stats`](#stats) | counts: sentence lengths, repeats, adverbs, filter words, dialogue |
| [`suggest`](#suggest) | validate and add suggestions from a JSON file |
| [`render`](#render) | rewrite suggestions.md, review.md and the provenance ledger |
| [`ledger`](#ledger) | provenance ledger; --accept checks a set against the limit |
| [`apply`](#apply) | apply the author's accepted IDs to a new file next to clean.md |
| [`export`](#export) | review.docx with tracked changes and comments for Word or Google Docs |
| [`feedback`](#feedback) | record which IDs the author took and turned down; updates author preferences |
| [`author`](#author) | print an author's preferences |
| [`override`](#override) | turn human-authored mode off for one job, quoting the user |
| [`status`](#status) | summary of a job |

## Options for every command

```text
usage: ew.py [-h] [--version] [--works WORKS]
             {intake,check,show,ripple,chunk,stats,suggest,render,ledger,apply,export,feedback,author,override,status} ...

editwright: intake, cleanup, counts, suggestions, provenance and apply for manuscript editing. The
source is never modified.

positional arguments:
  {intake,check,show,ripple,chunk,stats,suggest,render,ledger,apply,export,feedback,author,override,status}
    intake              snapshot and hash the source, write clean.md and cleanup-log.md
    check               confirm the source and its snapshot are unchanged (exit 1 if not)
    show                print numbered paragraphs of clean.md
    ripple              list paragraphs that may still state a fact the author changed
    chunk               split clean.md into chunks of whole paragraphs for long manuscripts
    stats               counts: sentence lengths, repeats, adverbs, filter words, dialogue
    suggest             validate and add suggestions from a JSON file
    render              rewrite suggestions.md, review.md and the provenance ledger
    ledger              provenance ledger; --accept checks a set against the limit
    apply               apply the author's accepted IDs to a new file next to clean.md
    export              review.docx with tracked changes and comments for Word or Google Docs
    feedback            record which IDs the author took and turned down; updates author
                        preferences
    author              print an author's preferences
    override            turn human-authored mode off for one job, quoting the user
    status              summary of a job

options:
  -h, --help            show this help message and exit
  --version             show program's version number and exit
  --works WORKS         works store (default: $EDITWRIGHT_WORKS, ~/.editwright.json 'works',
                        ~/editwright-works)
```

## intake

Snapshot and hash the source, write clean.md and cleanup-log.md

<details><summary>Usage and options</summary>

```text
usage: ew.py intake [-h] [--work WORK] [--title TITLE] [--author AUTHOR]
                    [--genre {fiction,nonfiction,novel,other,poetry,script,short-story}]
                    [--level {developmental,assessment,line,copy,proof,fact,full}] [--style STYLE]
                    [--text TEXT] [--source-ref SOURCE_REF] [--quotes {auto,curly,straight,keep}]
                    [--dashes {auto,em,double,keep}] [--keep-lines] [--no-headings]
                    source

positional arguments:
  source                the author's file (read-only)

options:
  -h, --help            show this help message and exit
  --work WORK           work slug (default: file name)
  --title TITLE
  --author AUTHOR
  --genre {fiction,nonfiction,novel,other,poetry,script,short-story}
  --level {developmental,assessment,line,copy,proof,fact,full}
  --style STYLE         style guide for the copy pass (chicago, ap, apa, mla, oxford, house)
  --text TEXT           text already extracted from the source (for PDF, EPUB, Google Docs
                        exports)
  --source-ref SOURCE_REF
                        where the source lives when it is not a local file (gdoc:<id>, a URL)
  --quotes {auto,curly,straight,keep}
  --dashes {auto,em,double,keep}
  --keep-lines          keep single line breaks (verse, scripts)
  --no-headings         do not mark chapter lines as headings
```

</details>

## check

Confirm the source and its snapshot are unchanged (exit 1 if not)

<details><summary>Usage and options</summary>

```text
usage: ew.py check [-h] [--against AGAINST] job

positional arguments:
  job

options:
  -h, --help         show this help message and exit
  --against AGAINST  a fresh export of a remote source (Google Doc) to compare
```

</details>

## show

Print numbered paragraphs of clean.md

<details><summary>Usage and options</summary>

```text
usage: ew.py show [-h] [--para PARA] [--file FILE] [--firsts] [--max-chars MAX_CHARS] job

positional arguments:
  job

options:
  -h, --help            show this help message and exit
  --para PARA           N or N-M
  --file FILE           another text file in the job folder
  --firsts              first sentence of each paragraph only (skim test)
  --max-chars MAX_CHARS
```

</details>

## ripple

List paragraphs that may still state a fact the author changed

<details><summary>Usage and options</summary>

```text
usage: ew.py ripple [-h] --before BEFORE --after AFTER [--json] job

positional arguments:
  job

options:
  -h, --help       show this help message and exit
  --before BEFORE  the old wording of the fact
  --after AFTER    the new wording
  --json
```

</details>

## chunk

Split clean.md into chunks of whole paragraphs for long manuscripts

<details><summary>Usage and options</summary>

```text
usage: ew.py chunk [-h] [--max-words MAX_WORDS] [--min-words MIN_WORDS] job

positional arguments:
  job

options:
  -h, --help            show this help message and exit
  --max-words MAX_WORDS
  --min-words MIN_WORDS
```

</details>

## stats

Counts: sentence lengths, repeats, adverbs, filter words, dialogue

<details><summary>Usage and options</summary>

```text
usage: ew.py stats [-h] [--json] target

positional arguments:
  target      job or text file

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## suggest

Validate and add suggestions from a JSON file

<details><summary>Usage and options</summary>

```text
usage: ew.py suggest [-h] [--replace-all] job file

positional arguments:
  job
  file           JSON list of suggestions (see references/suggestion-format.md)

options:
  -h, --help     show this help message and exit
  --replace-all  drop the existing suggestions first
```

</details>

## render

Rewrite suggestions.md, review.md and the provenance ledger

<details><summary>Usage and options</summary>

```text
usage: ew.py render [-h] job

positional arguments:
  job

options:
  -h, --help  show this help message and exit
```

</details>

## ledger

Provenance ledger; --accept checks a set against the limit

<details><summary>Usage and options</summary>

```text
usage: ew.py ledger [-h] [--accept ACCEPT] job

positional arguments:
  job

options:
  -h, --help       show this help message and exit
  --accept ACCEPT
```

</details>

## apply

Apply the author's accepted IDs to a new file next to clean.md

<details><summary>Usage and options</summary>

```text
usage: ew.py apply [-h] [--accept ACCEPT] [--author-text AUTHOR_TEXT] [--author-file AUTHOR_FILE]
                   [--docx] [--against AGAINST] [--from-snapshot]
                   job

positional arguments:
  job

options:
  -h, --help            show this help message and exit
  --accept ACCEPT       comma-separated IDs the author accepted
  --author-text AUTHOR_TEXT
                        ID=TEXT: words the author wrote for a query or in place of a proposal
  --author-file AUTHOR_FILE
                        JSON {ID: text} of words the author wrote
  --docx                also write the edited text as .docx
  --against AGAINST     a fresh export of the source (a Google Doc, say) to compare with the
                        intake snapshot
  --from-snapshot       build from the intake text although the source changed; only on the
                        author's plain words
```

</details>

## export

Review.docx with tracked changes and comments for Word or Google Docs

<details><summary>Usage and options</summary>

```text
usage: ew.py export [-h] [--out OUT] job

positional arguments:
  job

options:
  -h, --help  show this help message and exit
  --out OUT
```

</details>

## feedback

Record which IDs the author took and turned down; updates author preferences

<details><summary>Usage and options</summary>

```text
usage: ew.py feedback [-h] [--accepted ACCEPTED] [--rejected REJECTED] [--note NOTE] job

positional arguments:
  job

options:
  -h, --help           show this help message and exit
  --accepted ACCEPTED
  --rejected REJECTED
  --note NOTE
```

</details>

## author

Print an author's preferences

<details><summary>Usage and options</summary>

```text
usage: ew.py author [-h] name

positional arguments:
  name

options:
  -h, --help  show this help message and exit
```

</details>

## override

Turn human-authored mode off for one job, quoting the user

<details><summary>Usage and options</summary>

```text
usage: ew.py override [-h] [--reason REASON] [--off] job

positional arguments:
  job

options:
  -h, --help       show this help message and exit
  --reason REASON
  --off            turn human-authored mode back on
```

</details>

## status

Summary of a job

<details><summary>Usage and options</summary>

```text
usage: ew.py status [-h] job

positional arguments:
  job

options:
  -h, --help  show this help message and exit
```

</details>
