# OneDiff

[Website](https://recursiveai.org/onediff/) · [Docs](https://recursiveai.org/onediff/docs/) · [Cookbook](https://recursiveai.org/onediff/cookbook/)

**Document comparison and text diff for .NET: redlines of PDFs and
scans that understand moves, renumbering and changed values, with every
comparison checked complete, on a text core that matches GNU diff and
`git merge-file` exactly.** Pure managed code, no native dependencies,
nothing sent over the network. OneDiff is unaffiliated with any other
project named OneDiff.

[![NuGet](https://img.shields.io/nuget/v/RecursiveAI.OneDiff)](https://www.nuget.org/packages/RecursiveAI.OneDiff)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4)](#install)
[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

Two versions of a short contract, compared and written as a side-by-side
redline PDF: a changed value, a deleted clause, a clause moved up, and
the renumbering it caused reported as one change.

![A side-by-side redline: "thirty" replaced by "forty-five", a deleted insurance clause struck through in red, the governing-law clause shown in green as moved from 1.5 to 1.2, an inserted arbitration clause, and a summary that clauses 1.2 to 1.5 were renumbered](docs/img/redline-side-by-side.png)

```csharp
using OneDiff.Documents;
using OneDiff.Pdf;

PdfRedline.Register();                                  // once at startup

// Two forms: the changes as annotations on v2's own pages (for reviewers working
// in the PDF), or a new redline PDF laid out side by side (for reading or printing).
Redline.Create("v1.pdf", "v2.pdf", "markup.pdf");
var cmp = Comparison.Of("v1.pdf", "v2.pdf");
cmp.SaveAs("redline.pdf", PdfRedline.RenderedSideBySide, RedlineStyle.SideBySide);

// The change list itself.
foreach (var c in cmp.Changes.Where(c => c.IsSubstantive))
    Console.WriteLine($"{c.Kind}: {c.Old.Text} -> {c.New.Text}");
// Replace: thirty -> forty-five
// Delete: The supplier shall keep the goods insured against fire until delivery. ->
// Move: This agreement is governed by ... -> This agreement is governed by ...
// Insert:  ->  thirty days'
// Insert:  -> Disputes shall be referred to arbitration in London.
```

## Why OneDiff

- **Nothing is silently dropped.** Every comparison is checked: old plus
  the changes gives new, and new minus the changes gives old. Differences
  a setting hides (typography, page numbers, comments) are counted in a
  ledger on the report, never discarded. If a grouping cannot be proved
  complete, the engine falls back to a coarser one and says so; strict
  mode throws instead ([the compare model](docs/compare-model.md)).
- **Changes the way a reviewer reads them.** Moves, splits and merges are
  followed; a renumbering and the cross-references it touched, or a
  renamed defined term, are one change; values are typed
  (`30 days → 60 days`), so you can filter to what changed in substance
  ([change semantics](docs/semantics.md)).
- **PDFs and scans in, the forms people use out.** Changes marked as real
  annotations on the original PDF pages, a rendered redline PDF (inline
  or side by side), an HTML page, or a versioned JSON change list. Scans
  are read through a local OCR engine, and a difference that may be a
  recognition error is flagged ([PDF](docs/pdf.md), [scans](docs/ocr.md),
  [every redline look](docs/samples/README.md)). Combine several
  reviewers' copies, or follow a chain of versions
  ([combine](docs/combine.md)).
- **An exact, fast text core.** Myers, patience and histogram diff over
  any sequence, unified and diff-match-patch patches with fuzzy apply,
  and three-way merge. Myers' edit length equals GNU diff's minimum on
  9,483 code and prose file pairs; merge output equals `git merge-file` byte for
  byte on 2,599 real merges in all three conflict styles. Against DiffPlex
  and diff-match-patch every area is faster on geometric mean; the worst
  single row is 1.13× slower ([results](docs/results.md)).
- **Deterministic and portable.** The same inputs and settings give
  byte-identical output on every machine. NativeAOT, trimming and
  WebAssembly work.

Word, Excel and PowerPoint files are not read: export them to PDF and
compare the PDFs.

## Install

```sh
dotnet add package RecursiveAI.OneDiff.Pdf        # compare PDFs (brings in the engine and the text core)
dotnet add package RecursiveAI.OneDiff.Ocr        # also read scans
dotnet add package RecursiveAI.OneDiff            # only the text core, no dependencies
dotnet tool install --global RecursiveAI.OneDiff.Tool   # onediff compare v1.pdf v2.pdf -o markup.pdf
```

Target framework `net10.0`. The namespace is `OneDiff`.

| Package | What it is |
|---|---|
| `RecursiveAI.OneDiff` | The text core: diff, patches, merge. Depends on nothing beyond .NET. |
| `RecursiveAI.OneDiff.Documents` | The comparison engine and its outputs: report, HTML, JSON; plain-text inputs. |
| `RecursiveAI.OneDiff.Pdf` | PDF in; changes marked on the original pages or a rendered redline PDF out. |
| `RecursiveAI.OneDiff.Ocr` | Scanned PDFs and images in, with each word's recognition confidence. |
| `RecursiveAI.OneDiff.Tool` | The `onediff` command: `diff`, `patch`, `merge`, `compare`, `combine`, `chain`. |

The text core on its own:

```csharp
using OneDiff;
using OneDiff.Merge;

string patch = Diff.Unified("one\ntwo\nthree\n", "one\n2\nthree\n");        // a unified diff
TextMerge merged = Diff.Merge("a\nb\nc\n", "A\nb\nc\n", "a\nb\nC\n");       // three-way, as git merges
Console.Write(merged.Text);                                              // A b C, no conflicts
```

## Where to go

- **Using it:** [docs/index.md](docs/index.md), and runnable
  [samples](samples/OneDiff.Samples/Samples.cs) for each task. Every layer
  is public: the comparison is five stages over immutable values, and the
  alignment is a value a reviewer can correct and run again
  ([alignment](docs/alignment.md)).
- **Migrating:** [from DiffPlex](docs/migrating-from-diffplex.md),
  [from WmlComparer or Docxodus](docs/migrating-from-wmlcomparer.md).
- **Evidence:** [measured results](docs/results.md), including the rows
  that lose; nothing beyond that page is claimed.
- **Building from source:** [docs/building.md](docs/building.md).
- **What changed:** [CHANGELOG.md](CHANGELOG.md).

## License

Licensed under either of [MIT](LICENSE-MIT) or
[Apache-2.0](LICENSE-APACHE) at your option.

Copyright (c) Recursive AI, LLC.
