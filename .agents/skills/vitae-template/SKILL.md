---
name: vitae-template
description: Update or troubleshoot the vitae R package's R Markdown CV templates, including layout, spacing, YAML options, assets, and entry rendering.
---

# Update a vitae template

Work from the vitae repository root and follow `AGENTS.md`. Identify the template from the requested name or the starter document's `output: vitae::<format>`. Inspect the files below to find where the requested behavior is defined.

| Change | Where to look |
| --- | --- |
| Starter content or example YAML | `inst/rmarkdown/templates/<format>/skeleton/skeleton.Rmd` |
| Template picker name, description, or directory behavior | `inst/rmarkdown/templates/<format>/template.yaml` |
| Layout, Pandoc variables, or LaTeX overrides | `inst/rmarkdown/templates/<format>/resources/` |
| Base LaTeX commands, styles, fonts, or images | The target template's `skeleton/` directory and any assets under `resources/` |
| Output-format arguments, resource paths, or template-specific entry markup | `R/<format>.R` |
| Shared rendering or entry behavior | `R/cv_document.R`, `R/00_entries.R`, and the relevant entry constructor or `knit_print` method |

Search for the command or YAML key across the target template, its R output-format function, and `vignettes/`. For LaTeX commands, read the base definition and any later overrides. If the change affects an entry, follow the template's registered formatter and inspect the arguments it passes into the command. For a top-level YAML setting consumed directly by Pandoc, use the existing template syntax. For a setting nested under the output format, check how the R function passes options into Pandoc or rmarkdown.

## Example — Crisp entry spacing

`R/crisp.R` emits five arguments for `\cventry`. The fifth is the description. The base command lives in `skeleton/crisp.cls`, and `resources/crisp.tex` overrides it. To change the effective spacing, edit the override and use the Pandoc conditional pattern from `spacing_before_section_title`. Apply `spacing_after_cventry` to every entry when set. When omitted, use `\ifempty{#5}` to select `0.1mm` for entries without a description or `-1.8mm` for entries with one. This top-level YAML key needs no change to the R formatter.

Document new or changed public options in the relevant vignette, such as `vignettes/yaml_header_setting.Rmd` for this example, and record user-facing changes in `NEWS.md`. Update the starter YAML when the change should appear in newly created documents.

## Verify

Render a copy of the affected starter document in a temporary directory using the working tree. Exercise both omitted and explicit options when defaults matter, including an explicit zero length for spacing. For the Crisp example, include entries with and without descriptions and inspect the intermediate TeX with `keep_tex: true`. Run the local template suite with `Rscript -e 'devtools::test(filter = "template")'` when the rendering dependencies are available. These tests skip CI and CRAN. If R or LaTeX dependencies block a PDF render, use Pandoc directly to check template substitution and report the limit of that check.

## Summarize the changes

After completing a request, list the changes in concise Markdown bullet points in the final response. Link to the relevant files and call out any new options, defaults, or behavior changes. State what you verified and mention any checks you could not run.
