# rovsim: the ROV simulator and its ROS 2 setup

A browser ROV simulator (`nodes/rov_sim/web/`, about 11 MB of the repo) with a
small ROS 2 side: Mac and Pi setup scripts, a serial bridge, Pico and micro:bit
examples, and nodes that drive the same pool from ROS 2. Students are grades 6
to 12. The author is the classroom teacher.

Shared rules (voice, working rules, ports, keys, school filter) are in
`~/.claude/CLAUDE.md`. `README.md` and `nodes/rov_sim/README.md` hold the file
map and how to run things; read them first.

## The family of sites

| Repo | Address | What it holds |
|---|---|---|
| `porttack/rovsim` (this, local folder `../macros2`; was `slvusd/ros2lab`) | rovsim.porttack.com | The simulator, its handouts and the ROS 2 setup |
| `porttack/rov` (`../rov`) | rov.porttack.com | Common ROV lessons and links to the others |
| `porttack/slvrov` (`../slvrov`) | slvrov.porttack.com | The SLV program: calendar, newsletter, year view |
| `slvusd/slvrov` (`../slvrov-team`) | none | The students' GitHub project board and robot code |

The repo moved from `slvusd/ros2lab` to `porttack/rovsim` on 2026-12-13 (the domain is verified on the author's
personal account, and GitHub checks verification against the account that owns the repo). The old address redirects.
Students who need to edit it must be added as collaborators; the school org's access no longer applies.

## How it is published

- `site/` is the landing page. `nodes/rov_sim/web/` is the simulator.
  `.github/workflows/pages.yml` assembles both into one site (landing page at
  the root, simulator at `/app/`, `tests/` folders left out) and deploys it.
- Settings, Pages, Source must be **GitHub Actions**, with the custom domain
  `rovsim.porttack.com` set there. DNS: CNAME `rovsim` to `porttack.github.io`
  (DNS only, not proxied, so GitHub can issue the certificate).
- Everything the sim page loads is relative, so it works at `/app/` and from a
  folder on the author's own computer. Keep it that way: no absolute `/paths`.
- `python3 nodes/rov_sim/tools/serve_web.py` serves the simulator alone on
  port 8000. To see the assembled site, copy `site/` and `web/` as the
  workflow does and serve that on port 4016.
- Old addresses `rov.porttack.com/sim/` and `slvrov.porttack.com/sim/` (the
  simulator used to be copied into those repos) forward to `/app/`, keeping the
  `?` options and `#`. Do not break options such as `?mission=`, `?code=on`,
  `?controls=`, `?camera=`: handouts and slides link to them.

## Privacy

`site/privacy/index.html` (`/privacy/`, linked from the landing page) says what the site loads and stores: settings, the music
setting and the Python text from the Code window in localStorage (`rovWaterFx`, `rovHOnly`, `rovQuality`,
`rovMissionFolded`, `rovsim.music`, `rovCode`), React and Babel from unpkg.com on the slides page, no cookies, forms or
analytics. **Change that page first** when a new localStorage key, outside host, form or hosted server is added. The
unpkg.com load contradicts the no-outside-code rule below; vendoring React and Babel would remove it and the sentence
about it. The FERPA and children's wording is a legal claim copied from learn, and the author owns it.

## Rules

- **No network use, no outside code.** The page must not load scripts, fonts or
  images from other sites. Vendored libraries are in `web/vendor/`
  (Three.js, Brython, OrbitControls); see its README for licences. Do not add
  analytics or a CDN link.
- **Source documents stay private.** The MATE manuals (CC BY-NC-ND) live in
  `attic/`, which is gitignored; never commit them or publish their text. The
  missions are the author's own summaries.
- **The simulator is a teaching tool, not a statement of the rules.** When a
  mission mirrors a MATE task, cite the manual's printed page (not the PDF
  index) and say it is the author's reading.
- No em or en dashes in student-facing text (help, handouts, the landing page).
  Code is exempt.
- A change to the web page needs a hard reload (`serve_web.py` sends no-cache
  headers for that reason). After a physics change run
  `python3 nodes/rov_sim/test_physics.py` (about 20 seconds; no ROS or browser
  needed). The browser's own tests are in the `tests/` folders under `web/`
  and are left out of the published site.
- **Licence (`LICENSE`):** MIT for code, CC BY-NC-SA 4.0 for the written content, and the vendored libraries
  and the music keep their own licences. The author chose to follow the other sites; the third-party list there
  must be updated when a library or media file is added or replaced. The music's CC BY 3.0 credit must stay with it.
- Commit only the files for the task. Never push; the author pushes.
