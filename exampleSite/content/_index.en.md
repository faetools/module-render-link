---
title: The Home Page
id: 'e46d4350-ce85-43bf-b7b3-1bec0e79ba0f'
---

We are demonstrating a ref.

I can reference [by ID](/e719a573-8d52-4a83-9e4c-7f8949e975ca "a title")

I can also reference an [anchor](/e719a573-8d52-4a83-9e4c-7f8949e975ca#a9cc6fd1-4d87-4c16-827b-94adf0fabcdd).

If I reference [a page in draft](/4068bd4a-0ebc-4cbd-bd5a-31c97f0f5ef2), it won't render as a link. It will generate a warning unless it's an ID.

<!--
A [link that can't be found won't be rendered as such](/foo).
We are commenting this out because it will cause a warning and for now we panic on warnings.
-->

If I link to an [external site](https://www.google.com/) it opens in a new tab.

Here is {{< a href=https://www.google.com/ class=red title="This is the Title!" >}}a link via a shortcode{{< /a >}}.
