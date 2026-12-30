Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-render-link
```

Links in Markdown need nothing else:

```markdown
See [how it works](/how-it-works/), or [the same page by its ID](/e719a573-8d52-4a83-9e4c-7f8949e975ca).
```

For the second, the page has the ID in its front matter:

```yaml
id: e719a573-8d52-4a83-9e4c-7f8949e975ca
```

A link by an ID that no page has yet becomes plain text without a warning, so you can link to a draft.

The shortcode `a` takes more, such as a class or a download, and templates have a partial of the same name:

```go-html-template
{{< a href="https://example.org/report.pdf" class="button" download="Report 2026.pdf" >}}Download the report{{< /a >}}
```

Links to files of the site itself, such as `/report.pdf`, and to telephone numbers, `tel:`, are not supported yet and become plain text.

Links have the class `external`, `internal` or `anchor`, for a style of your own.

### Data about other sites

Where the site has `data/links`, the module looks up each link to another site in it, by address. An entry's `data` can hold `title`, for the link's title, `location`, the address it moved to, and `doNotLink`, for a dead link, which becomes plain text. The build warns of each address without an entry.
