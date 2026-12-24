# CV as code

`Kirill_Dmitriev_CV.yaml` is the master CV, rendered with [RenderCV](https://github.com/rendercv/rendercv).

Build locally:

```sh
pip install "rendercv[full]==2.8"
cd cv && rendercv render Kirill_Dmitriev_CV.yaml
```

Output lands in `cv/rendercv_output/` (PDF, Markdown, HTML, PNG). It is not committed.

- Every push or PR that touches `cv/` runs **Build CV** and attaches the PDF, Markdown and HTML as a workflow artifact.
- Every push to `master` publishes the PDF with the site at `/cv.pdf`.

Using it for job sites:

- **Indeed:** upload the PDF; Indeed parses it into your profile, so check the parsed fields once.
- **LinkedIn:** copy sections from the Markdown output into the About and Experience fields, and attach the PDF under Featured.
- **Variants** (for example a Germany version with date of birth and certificates): copy the YAML to a new file, such as `Kirill_Dmitriev_CV_DE.yaml`, and render it the same way.
