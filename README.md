# Rishabh Raj’s portfolio

A static Astro portfolio focused on backend engineering, distributed systems, and AI tooling. The home page introduces Rishabh and links to Work, Experience, Blog, and Contact. Contact is a section on the home page.

## Run locally

Use Node.js 24 and pnpm. Install dependencies with `pnpm install --frozen-lockfile`, then run `pnpm dev` and open the URL Astro prints. To check the production version, run `pnpm build` followed by `pnpm preview`. Astro generates `dist/` from the source files.

## Production releases

The portfolio is live at [rishabhkunwar04.vercel.app](https://rishabhkunwar04.vercel.app/). The production branch is **`feature/first-preview`**. A push or merge to this branch triggers a production build through Vercel’s GitHub integration. Each successful release gets its own deployment URL. Vercel points the stable public address at the new deployment so visitors can keep using the same link.

### How hosting is configured

These settings are already in place. Use them if you need to reconnect the project.

| Setting | Value |
| --- | --- |
| Git source | [rishabhkunwar04/MyPortfolio](https://github.com/rishabhkunwar04/MyPortfolio), with the Vercel GitHub App granted access to this repository |
| Vercel project | [KunwarSaa / my-portfolio](https://vercel.com/kunwar-saa/my-portfolio), Hobby plan |
| Production branch | `feature/first-preview` |
| Build | Astro preset, repository root (`./`), pnpm lockfile, `pnpm build` runs `astro build` |
| Published files | `dist/` contains the generated HTML, bundled scripts and styles, and files copied from `public/` |
| Domain | `rishabhkunwar04.vercel.app` is assigned to Production. Vercel manages DNS and HTTPS for this address. |

### Release a change

1. **Start from the current production code.** For a first checkout, run `git clone https://github.com/rishabhkunwar04/MyPortfolio.git` and enter the `MyPortfolio` directory. In an existing checkout, start with a clean working tree. Switch to the production branch and update it.

   ```sh
   git switch feature/first-preview
   git pull --ff-only origin feature/first-preview
   ```

2. **Make and test the change.** Use the file guide below to find the source. With Node.js 24 and pnpm installed, run the following commands. Open the URL printed by the preview server and check the changed page directly. Press Ctrl+C to stop the server.

   ```sh
   pnpm install --frozen-lockfile
   pnpm build
   pnpm preview
   ```

3. **Commit and push the release.** Stage the files you intend to publish and inspect the staged diff. For example, after updating the blog data:

   ```sh
   git add src/data/posts.ts
   git diff --cached
   git commit -m "Add the latest blog post"
   git push origin feature/first-preview
   ```

   For review before release, create a separate branch before editing, push it, and open a pull request targeting `feature/first-preview`. Review its Vercel Preview deployment, then merge the pull request to trigger Production.

4. **Follow the production build.** Open the deployment for the pushed commit. Check its branch, commit SHA, and **Production** environment. Vercel checks out that commit, installs dependencies, builds the static site, and assigns the production domain when the deployment is ready. [Project deployments](https://vercel.com/kunwar-saa/my-portfolio/deployments)

5. **Verify the public result.** Open the stable address and check the specific change you released. For a navigation or layout change, also open a project detail page directly, follow a blog link, and download the résumé. [Live portfolio](https://rishabhkunwar04.vercel.app/)

### Troubleshooting and rollback

- **No deployment for the commit.** Check that the commit reached the expected GitHub branch. If Vercel reports a repository access error, check that its GitHub App can access `rishabhkunwar04/MyPortfolio` and that the Vercel project is connected to that repository.
- **Build failed.** Open the failed deployment’s build log and find the first installation or build error. Reproduce it locally with the commands in step 2, fix it, and push a new commit. The last successful production deployment continues serving visitors.
- **Build succeeded but the release is broken.** On the Vercel project overview, use **Instant Rollback** if an earlier production release is available. On Hobby, the eligible target is the immediately preceding production deployment. Check its commit and domain before confirming, then verify the live site. Fix or revert the offending change in Git and push it. After an instant rollback, Vercel pauses automatic domain assignment. Use **Manage** on the production deployment to promote the verified fix and resume automatic releases. [Vercel rollback guide](https://vercel.com/docs/instant-rollback)

## Where to make changes

| Area | Source and editing notes |
| --- | --- |
| Shared navigation and styles | `src/layouts/Site.astro` owns the header, active links, résumé download, and hiring link. `src/style.css` contains shared and home styles. Several pages and components also have scoped styles. |
| Home and contact | `src/pages/index.astro` contains the name, role, employer badges, and contact links. `src/components/ExpertiseAndTools.astro` owns the expertise copy and scrolling tool list. |
| Hero and portrait | `src/signalRibbon.ts` draws the ribbon behind the name. `src/motion.ts` controls playback, pointer response, and reduced motion. The separate split portrait below the hero lives in `src/components/PortraitIntro.astro` and uses `public/rishabh-portrait.webp`. |
| Work | Edit `src/data/projects.ts` for project records. The first project is featured on `src/pages/work/index.astro`, which also builds the employer filters. Each slug generates a detail page via `src/pages/work/[slug].astro`. Check `src/components/SystemPreview.astro` when changing artwork and `src/work.css` for detail-page styles. |
| Experience and résumé | Edit roles and highlights in `src/pages/experience.astro`. Check the home employer badges when changing employment dates. The downloadable résumé is a separate file at `public/rishabh-raj-resume.pdf`. |
| Blog | Add entries to `src/data/posts.ts`. The page and its featured artwork are in `src/pages/blog.astro`. |

## Adding the next blog post

Each entry needs a title, a short summary, the published LinkedIn post URL, and a list of topics. Reuse existing topic spellings to group related posts. Put the entry first to feature it under **Start here**, or append it to keep the existing feature. The shelf, topic bubbles, filters, and counts update from the array. The optional `redirects` cover draws the 301/302 diagram for the first published article. Omit the cover for an article without matching artwork.

## Design and content decisions

- Keep the dark layout, prominent name, and compact navigation with a clear active-page indicator. The reference screenshots guided layout and hierarchy. Use Rishabh’s own portrait, work, and writing.
- Keep the name readable over the animated ribbon. Preserve the pause control and reduced-motion behavior when changing the artwork. Check the hero and portrait at desktop and phone widths.

