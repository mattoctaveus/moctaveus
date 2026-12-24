name: Automatically Update GitHub Projects

on:
  schedule:
    - cron: "7,22,37,52 * * * *"

  workflow_dispatch:

  repository_dispatch:
    types:
      - project-updated

  push:
    branches:
      - main
    paths:
      - ".github/workflows/update-projects.yml"
      - "README.md"

permissions:
  contents: write

concurrency:
  group: update-github-projects
  cancel-in-progress: false

jobs:
  update-projects:
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Checkout profile repository
        uses: actions/checkout@v6
        with:
          ref: main

      - name: Generate project portfolio
        env:
          REPO_METADATA_TOKEN: ${{ secrets.REPO_METADATA_TOKEN }}
          PUBLISH_PRIVATE_METADATA: ${{ vars.PUBLISH_PRIVATE_METADATA }}

        run: |
          python3 <<'PYTHON'

          import html
          import json
          import os

          from datetime import datetime, timezone
          from pathlib import Path
          from urllib.parse import quote, urlencode
          from urllib.request import Request, urlopen
          from urllib.error import HTTPError

          # GitHub account configuration
          username = "mattoctaveus"

          # Exclude profile repositories
          excluded = {
              "mattoctaveus",
              "moctaveus"
          }

          # Validate authentication
          token = os.environ.get("REPO_METADATA_TOKEN", "")

          if not token:
              raise SystemExit(
                  "Missing REPO_METADATA_TOKEN repository secret."
              )

          # Confirm authorization to publish private metadata
          if os.environ.get(
              "PUBLISH_PRIVATE_METADATA", ""
          ).lower() != "true":

              raise SystemExit(
                  "Set PUBLISH_PRIVATE_METADATA to true "
                  "to approve publishing private project metadata."
              )

          # GitHub API headers
          headers = {
              "Authorization": f"Bearer {token}",
              "Accept": "application/vnd.github+json",
              "X-GitHub-Api-Version": "2022-11-28",
              "User-Agent": "Portfolio-Updater"
          }

          # Secure GitHub API requests
          def github(path, params=None):

              url = "https://api.github.com" + path

              if params:
                  url += "?" + urlencode(params)

              request = Request(url, headers=headers)

              try:
                  with urlopen(
                      request,
                      timeout=30
                  ) as response:

                      return json.load(response)

              except HTTPError as error:

                  raise RuntimeError(
                      f"GitHub API returned HTTP {error.code}"
                  ) from None

          # Retrieve all owned public and private repositories
          repositories = {}
          page = 1

          while True:

              batch = github("/user/repos", {
                  "visibility": "all",
                  "affiliation": "owner",
                  "sort": "pushed",
                  "direction": "desc",
                  "per_page": 100,
                  "page": page
              })

              if not isinstance(batch, list):
                  raise RuntimeError(
                      "Unexpected GitHub repository response."
                  )

              for repo in batch:

                  if repo["owner"]["login"].lower() != username.lower():
                      continue

                  if repo["name"].lower() in excluded:
                      continue

                  # Prevent duplicate repositories
                  repositories[repo["id"]] = repo

              if len(batch) < 100:
                  break

              page += 1

          if not repositories:
              raise RuntimeError(
                  "No projects returned. "
                  "Check token owner and repository permissions."
              )

          # Preserve existing project descriptions and technologies
          details = {

              "canadian-fraud-and-cybercrime-analysis": (
                  "Canadian Fraud and Cybercrime Analysis",
                  "Canadian fraud and cybercrime data analysis "
                  "and dashboard visualization.",
                  ["Python"]
              ),

              "mybudget": (
                  "MyBudget",
                  "Budget management application for tracking "
                  "income, expenses, savings, and financial transactions.",
                  ["C#"]
              ),

              "mybudget-02-refactored": (
                  "MyBudget – Refactored",
                  "Refactored budget management application, "
                  "focusing on code organization and maintainability.",
                  []
              ),

              "desenvolve01.github.io": (
                  "Credit Data Analysis",
                  "Exploratory analysis of customer credit information "
                  "using data processing and visualization techniques.",
                  [
                      "Python",
                      "Pandas",
                      "NumPy",
                      "Matplotlib",
                      "Google Colab"
                  ]
              ),

              "invoice-calculator": (
                  "Invoice Calculator",
                  "Application designed to simplify invoice calculations.",
                  []
              ),

              "finalprojecthumber": (
                  "FinalProjectHumber",
                  "Layered employee and department assignment REST API. "
                  "Verified 31 automated tests and 45 Postman assertions passed.",
                  [
                      "C#",
                      "ASP.NET Core",
                      ".NET 10",
                      "EF Core",
                      "SQL Server",
                      "Swagger",
                      "xUnit",
                      "Postman"
                  ]
              )
          }

          # Protect Markdown formatting
          def clean(value):

              text = html.escape(
                  " ".join(str(value).split())
              )

              replacements = {
                  "\\": "&#92;",
                  "|": "&#124;",
                  "[": "&#91;",
                  "]": "&#93;",
                  "*": "&#42;",
                  "_": "&#95;",
                  "`": "&#96;",
                  "~": "&#126;",
                  "@": "&#64;"
              }

              for old, new in replacements.items():
                  text = text.replace(old, new)

              return text

          # Convert GitHub dates into UTC
          def parse_date(value):

              if not value:
                  return datetime.min.replace(
                      tzinfo=timezone.utc
                  )

              return datetime.fromisoformat(
                  value.replace("Z", "+00:00")
              ).astimezone(timezone.utc)

          def format_date(value):

              if not value:
                  return "Not available"

              return parse_date(value).strftime(
                  "%Y-%m-%d %H:%M"
              )

          # Sort newest projects first
          sorted_repos = sorted(
              repositories.values(),
              key=lambda repo: parse_date(
                  repo.get("pushed_at")
              ),
              reverse=True
          )

          # Create one professional portfolio table
          rows = [
              "| Project | Visibility | Description & Results | Technologies & Languages | Last Push (UTC) |",
              "| --- | --- | --- | --- | --- |"
          ]

          counts = {
              "Public": 0,
              "Private": 0
          }

          language_fallbacks = 0

          for repo in sorted_repos:

              name = repo["name"]
              name_key = name.lower()

              title, fallback_description, known_tech = details.get(
                  name_key,
                  (name, "", [])
              )

              description = (
                  repo.get("description")
                  or fallback_description
                  or "Description not provided"
              )

              # Identify repository visibility
              private = bool(repo.get("private"))

              visibility = "Private" if private else "Public"

              counts[visibility] += 1

              visibility_label = (
                  "🔒 Private"
                  if private
                  else "🌐 Public"
              )

              if repo.get("fork"):
                  visibility_label += " · Fork"

              if repo.get("archived"):
                  visibility_label += " · Archived"

              encoded_name = quote(name, safe="")

              # Private repositories have no public clickable link
              project_cell = clean(title)

              # Public repositories remain clickable
              if not private:

                  project_cell = (
                      f"[{project_cell}]"
                      f"(https://github.com/{username}/{encoded_name})"
                  )

              # Retrieve actual repository languages
              tech = list(known_tech)

              try:

                  languages = github(
                      f"/repos/{username}/{encoded_name}/languages"
                  )

                  if not isinstance(languages, dict):
                      raise RuntimeError(
                          "Unexpected language response."
                      )

                  tech.extend(
                      sorted(
                          languages,
                          key=languages.get,
                          reverse=True
                      )
                  )

              except RuntimeError:

                  language_fallbacks += 1

              # Primary programming language fallback
              if repo.get("language"):
                  tech.append(repo["language"])

              # Prevent duplicate technologies
              unique_tech = {}

              for technology in tech:

                  unique_tech.setdefault(
                      technology.casefold(),
                      technology
                  )

              technology_cell = (
                  ", ".join(unique_tech.values())
                  or "Not specified"
              )

              # Add repository to the portfolio table
              rows.append(
                  f"| {project_cell} "
                  f"| {clean(visibility_label)} "
                  f"| {clean(description)} "
                  f"| {clean(technology_cell)} "
                  f"| {format_date(repo.get('pushed_at'))} |"
              )

          # Read profile README
          path = Path("README.md")

          readme = path.read_text(
              encoding="utf-8"
          )

          start = "<!-- PROJECTS:START -->

| Project | Visibility | Description & Results | Technologies & Languages | Last Push (UTC) |
| --- | --- | --- | --- | --- |
| FinalProjectHumber | Private (manual) | Layered employee and department assignment REST API. 31 automated tests and 45 Postman assertions passed. | C#, ASP.NET Core, .NET 10, EF Core, SQL Server, Swagger, xUnit, Postman | 2026-12-24 |
| [MyBudget](https://github.com/mattoctaveus/MyBudget) | Public | &#42;&#42;MyBudget – C# Project&#42;&#42; Developed a budget management application using C# to track income, expenses, and savings, manage financial transactions, and improve personal budget planning. | C# | 2026-10-30 10:22 |
| [final&#95;project&#95;01](https://github.com/mattoctaveus/final_project_01) | Public | Description not provided | Jupyter Notebook | 2026-08-13 20:58 |
| [Credit Data Analysis](https://github.com/mattoctaveus/desenvolve01.github.io) | Public | Exploratory data analysis of customer credit information using data processing and visualization techniques. | Python, Pandas, NumPy, Matplotlib, Google Colab, Jupyter Notebook | 2025-08-03 16:30 |
| [oneChangeCurso](https://github.com/mattoctaveus/oneChangeCurso) | Public | Description not provided | CSS, HTML | 2025-02-27 15:30 |
| [aula02.github.io](https://github.com/mattoctaveus/aula02.github.io) | Public | Description not provided | JavaScript, HTML | 2025-02-04 00:12 |
| [app-planeta-completo](https://github.com/mattoctaveus/app-planeta-completo) | Public | Description not provided | Dart, Nix, HTML, Kotlin | 2025-02-04 00:01 |
| [app-calculadora-completo](https://github.com/mattoctaveus/app-calculadora-completo) | Public | Description not provided | Dart, Nix, HTML, Kotlin | 2025-01-31 13:17 |
| [app-jogo-da-velha-octa](https://github.com/mattoctaveus/app-jogo-da-velha-octa) | Public | Description not provided | Dart, Nix, HTML, Kotlin | 2024-12-14 00:40 |
| [app-calculadora02](https://github.com/mattoctaveus/app-calculadora02) | Public | Description not provided | Dart, Nix, HTML, Kotlin | 2024-12-12 16:37 |
| [app-calculadora-digital](https://github.com/mattoctaveus/app-calculadora-digital) | Public | Description not provided | Dart, Nix, HTML, Kotlin | 2024-12-11 22:55 |
| [project01-app-layout](https://github.com/mattoctaveus/project01-app-layout) | Public | Description not provided | Dart, Nix, HTML, Kotlin | 2024-12-10 15:22 |
| [projeto-carona.github.io](https://github.com/mattoctaveus/projeto-carona.github.io) | Public | Description not provided | Python | 2024-12-06 11:14 |
| [projeto-carona01](https://github.com/mattoctaveus/projeto-carona01) | Public | Description not provided | Not specified | 2024-12-02 15:36 |

<!-- PROJECTS:END -->"

          # Validate README markers
          if readme.count(start) != 1 or readme.count(end) != 1:

              raise ValueError(
                  "Missing or duplicate PROJECTS markers."
              )

          first = readme.index(start)
          last = readme.index(end)

          if last <= first:

              raise ValueError(
                  "Invalid PROJECTS marker order."
              )

          # Update only the project portfolio section
          updated = (
              readme[:first]
              + start
              + "\n\n"
              + "\n".join(rows)
              + "\n\n"
              + end
              + readme[last + len(end):]
          )

          path.write_text(
              updated,
              encoding="utf-8"
          )

          # Display execution results without exposing credentials
          print(f"Public projects: {counts['Public']}")
          print(f"Private projects: {counts['Private']}")
          print(f"Total projects: {len(sorted_repos)}")
          print(f"Language lookup fallbacks: {language_fallbacks}")

          print("Project portfolio generated successfully.")

          PYTHON

      - name: Commit and push portfolio
        run: |

          git config user.name "github-actions[bot]"

          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"

          git add README.md

          if git diff --cached --quiet; then

            echo "Everything is up to date."

          else

            git commit -m "Automatically update GitHub project portfolio"

            git push origin main

            echo "GitHub portfolio updated successfully."

          fi
