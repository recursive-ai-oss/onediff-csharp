# RecursiveAI.OneDiff

**Document comparison and text diff for .NET: redlines of PDFs and scans that understand moves, renumbering and changed values, with every comparison checked complete, on a text core that matches GNU diff and git merge-file exactly.**

The text core: Myers (linear space), patience and histogram diff over any sequence; line, word, character and grapheme tokenizers; semantic and efficiency cleanup; unified and diff-match-patch patches with fuzzy apply; and three-way (diff3) merge with git's conflict styles. No dependency beyond the .NET base class library; `net10.0`, no native code, NativeAOT and trimming friendly.

```csharp
using OneDiff;
using OneDiff.Merge;

string patch = Diff.Unified("one\ntwo\nthree\n", "one\n2\nthree\n");        // a unified diff
string back  = Diff.ApplyUnified("one\ntwo\nthree\n", patch).Text;           // and back to the new text
TextMerge merged = Diff.Merge("a\nb\nc\n", "A\nb\nc\n", "a\nb\nC\n");       // three-way, as git merges
Console.Write(merged.Text);                                              // A b C, no conflicts
```

Depends on nothing but the base class library.

More: [migrating from DiffPlex](https://github.com/recursive-ai-oss/onediff-csharp/blob/main/docs/migrating-from-diffplex.md), [algorithms](https://github.com/recursive-ai-oss/onediff-csharp/blob/main/docs/diff-algorithms.md), [patches](https://github.com/recursive-ai-oss/onediff-csharp/blob/main/docs/patches.md), [merge](https://github.com/recursive-ai-oss/onediff-csharp/blob/main/docs/merge.md)

Source, issues and the full README: https://github.com/recursive-ai-oss/onediff-csharp. Measured results, including the rows that are pending or lose: [https://github.com/recursive-ai-oss/onediff-csharp/blob/main/docs/results.md](https://github.com/recursive-ai-oss/onediff-csharp/blob/main/docs/results.md).

This project is unaffiliated with any other project named OneDiff.

Licensed under MIT OR Apache-2.0. © Recursive AI, LLC.
