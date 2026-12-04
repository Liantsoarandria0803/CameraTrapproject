# Karoo Camera Trap — web presentation

Open `index.html` in a modern browser. The presentation and its images are stored locally, so it does not require a server or an internet connection. It is a fixed-screen presentation: the page does not scroll.

## Deploy to GitHub Pages

This folder is prepared as the root of a GitHub repository. Create a repository on GitHub, then upload the **contents** of `Karoo_Capstone_Web` so that `index.html`, `assets/`, `.nojekyll`, and `.github/` are at the repository root. Keep the default branch named `main`.

In the repository, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source. Push or commit the files to `main`; the workflow in `.github/workflows/deploy.yml` will publish the presentation automatically. You can track it in the **Actions** tab. After it succeeds, GitHub shows the site URL in the `github-pages` deployment environment, usually `https://<username>.github.io/<repository>/`.

If your default branch is not `main`, update the branch name in the workflow before pushing. The site uses relative asset paths, so it works from the repository's project URL without a custom domain.

## Controls

- Use the left and right arrow keys, Page Up / Page Down, the section labels, or the on-screen arrows to change slides.
- Swipe horizontally on a touch screen.
- Select the chart to enlarge it.
- Use the fullscreen button for presentation mode.

The web deck has ten slides and retains the source figures. Slides 4 to 6 redraw all four architectures as scalable diagrams based on the images in `architecture/`, including channel counts, tensor sizes, strides, expansion ratios and residual shortcuts. Tiny MobileNetV2 and Small MobileNetV2 S_c each have a dedicated slide with their own resource bars and model details. Slide 7 presents the results chart and model metrics. Slide 8 compares estimated MCU latency with measured CPU median and p99 times for three checkpoints, then contrasts prior expectations with observed recall and resource-use results. Resource bars show Flash, peak SRAM and latency as percentages of their MCU limits, including S_c before and after compression; the model comparison also lists parameter counts and MACs. The visual system follows the supplied reference screenshot: white background, navy typography, section markers across the top, and restrained page navigation at the bottom.
