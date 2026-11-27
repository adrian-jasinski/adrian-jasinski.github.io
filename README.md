# adrian-jasinski.github.io
Personal page showcasing my work in computational chemistry, cheminformatics, structural bioinformatics, AI-driven drug discovery, and open-source scientific software.

Live at https://adrian-jasinski.github.io/. One static `index.html`, no
build step; pictures in `img/`. Every push to `main` updates the site
about a minute later.

Preview locally:

```sh
python3 -m http.server -d ~/code/adrian-jasinski.github.io 8000   # http://localhost:8000
```

## Still to do

1. **Facts from LinkedIn.** `grep -n TODO index.html profile/README.md`
   shows where your current role, company and PhD details go. They are
   HTML comments now, so the page shows nothing wrong in the meantime.

2. **pymolish-studio site** (https://adrian-jasinski.github.io/pymolish-studio/).
   Its page is `docs/index.html` in the pymolish-studio repository and
   goes live from `master`. Merge the branch first, then:

   ```sh
   gh api -X POST repos/adrian-jasinski/pymolish-studio/pages \
     -f "source[branch]=master" -f "source[path]=/docs"
   gh repo edit adrian-jasinski/pymolish-studio \
     --homepage https://adrian-jasinski.github.io/pymolish-studio/
   ```

3. **Profile README** (the page at github.com/adrian-jasinski).
   `profile/README.md` is its text. The repository name must be exactly
   `adrian-jasinski`:

   ```sh
   mkdir -p ~/code/adrian-jasinski && cp profile/README.md ~/code/adrian-jasinski/
   cd ~/code/adrian-jasinski
   git init -b main
   git add README.md && git commit -m "Profile README"
   gh repo create adrian-jasinski/adrian-jasinski --public --source . --push
   ```

   Its project picture comes from the pymolish-studio site, so it shows
   once step 2 is done.

4. **Profile details.** Your GitHub profile still links to an old
   LinkedIn address:

   ```sh
   gh api -X PATCH user -f blog=https://adrian-jasinski.github.io/
   ```

   Then pin pymolish-studio, pymolish, molgears and scholarlink on
   github.com/adrian-jasinski (Customize your pins).

## Later, if you want them

- A blog, as on patwalters.github.io: Jekyll with the AcademicPages
  theme, keeping this page as its home.
- Your own domain: a `CNAME` file holding the domain, and a DNS record at
  your registrar.
