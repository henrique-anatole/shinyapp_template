# Shiny App Template

A starting point for [Shiny](https://shiny.posit.co/) apps in R. It splits the app into small files with one job each, so that larger apps stay easy to read, test and extend.

- **One file per tab**, for both the interface and the server logic
- **Automatic loading**: any script added to `functions/`, `ui/` or `server/` is picked up at start-up
- **Functions kept apart from the app**, so they can be tested in R Markdown without launching Shiny

## Project structure

```mermaid
flowchart LR
    T1["Test each app function in<br/>a markdown environment"] --- T["functions_test.Rmd"]
    S1["Loads all files from<br/>the server folder"] --- S["server.R"]
    U1["Controls the main<br/>interface of the app"] --- U["ui.R"]
    G1["<b>First file to run</b><br/>Imports libraries<br/>Sets variables for the main environment<br/>Loads the functions folder<br/>Loads the ui folder"] --- G["global.R"]

    T --- APP
    S --- APP
    U --- APP
    G --- APP

    APP(["<b>App project<br/>basic file structure</b>"])

    APP --- FO["others"]
    APP --- FW["www"]
    APP --- FS["server"]
    APP --- FU["ui"]
    APP --- FF["functions"]

    FO --- O1["Optional: other required files,<br/>such as docs"]
    FW --- W1["Optional: CSS, JavaScript and<br/>other web files used by the app"]
    FS --- FS1["One file for the controls menu"]
    FS --- FS2["One file for the reactive functions"]
    FS --- FS3["One file for each tab"]
    FU --- FU1["One file for the controls menu"]
    FU --- FU2["One file for each tab"]
    FF --- FF1["One or more files with<br/>the functions required"]

    classDef app fill:#ffffff,stroke:#434b54,stroke-width:3px,color:#222222
    classDef file fill:#fde8e8,stroke:#ff5252,stroke-width:2px,color:#222222
    classDef folder fill:#f1dd98,stroke:#434b54,stroke-width:2px,color:#222222

    class APP app
    class T,S,U,G file
    class FO,FW,FS,FU,FF folder
```

<sub>Red: files in the project root. Yellow: folders.</sub>

```text
shinyapp_template/
├── global.R                    # First file to run
├── ui.R                        # Main interface
├── server.R                    # Loads everything in server/
├── functions_test.Rmd          # Tests functions outside the app
│
├── functions/                  # Functions used by the app
│   ├── select many tables.R
│   └── support_functions.R
│
├── ui/                         # Interface components
│   ├── controls_ui.R           # Controls menu (sidebar)
│   ├── debug_ui.R              # Optional debug tab
│   ├── tab_view_1_ui.R
│   └── tab_view_2_ui.R
│
├── server/                     # Server logic
│   ├── reactive_functions.R    # Reactives shared between tabs
│   ├── debug.R
│   ├── tab_view_1_server.R
│   └── tab_view_2_server.R
│
└── docs/                       # Other files
    └── export_doc.Rmd          # Parameterised report
```

### Files

| File | Purpose |
| --- | --- |
| `global.R` | Runs first. Imports libraries, loads `functions/`, sets shared variables, loads `ui/` and lists the files in `server/`. |
| `ui.R` | Controls the main interface: the title, the sidebar and which tabs are shown. |
| `server.R` | Sources every file in `server/` inside the server function, so each one can use `input` and `output`. |
| `functions_test.Rmd` | Loads `functions/` and lets you run each function in a markdown document. |

### Folders

| Folder | Contents |
| --- | --- |
| `functions/` | One or more files with the functions the app needs. |
| `ui/` | One file for the controls menu and one for each tab. |
| `server/` | One file for the reactive functions and one for each tab. Add one for the controls menu if it needs server logic, such as `renderUI()`. |
| `www/` | *Optional, not included.* CSS, JavaScript, images and other web files. Shiny serves this folder automatically. |
| Others | *Optional.* Any other files required, such as `docs/` for report templates. |

## Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/henrique-anatole/shinyapp_template.git
   ```

2. Install the packages that `global.R` loads:

   ```r
   install.packages(c("shiny", "readr", "tidyverse", "lubridate",
                      "CCAMLRGIS", "DT", "plotly"))
   ```

   `global.R` also loads `ccamlrtools`, which the example database queries use. If you don't have access to it, remove its `library()` call from `global.R` and delete `functions/select many tables.R`. `CCAMLRGIS` can also be removed if you don't need it.

3. Run the app from the project folder:

   ```r
   shiny::runApp()
   ```

> [!WARNING]
> `global.R` calls `rm(list = ls())`, which clears your R workspace. Save anything you need before running the app.

## Adding a new tab

1. **Create the interface** in `ui/my_tab_ui.R`:

   ```r
   my_tab <- tabPanel("My tab",
                      h3("My table"),
                      DTOutput("my_table"))
   ```

2. **Create the server logic** in `server/my_tab_server.R`. The output name must match the ID used in the interface:

   ```r
   output$my_table <- renderDT({
     datatable(head(iris), options = dt_options)
   })
   ```

3. **Add the tab** to `tabsetPanel()` in `ui.R`:

   ```r
   tabsetPanel(
     tab_view_1,
     tab_view_2,
     my_tab
   )
   ```

Both new files load automatically, so there is no need to `source()` them.

## Where to make other changes

| To | Edit |
| --- | --- |
| Add a sidebar input | `ui/controls_ui.R` |
| Share data between tabs | `server/reactive_functions.R` |
| Add a function | Any `.R` file in `functions/` |
| Add a library or global variable | `global.R` |
| Change the title or layout | `ui.R` |

## Testing and debugging

- **Test functions:** open `functions_test.Rmd`, set the variables that stand in for the app's inputs, and run the chunks one at a time. The included chunks are examples, so replace them with calls to your own functions.
- **Inspect inputs:** add `debug` to `tabsetPanel()` in `ui.R` to show the debug tab, then choose what it prints in `server/debug.R`.

## Conventions

- Name tab files in pairs: `<tab>_ui.R` and `<tab>_server.R`.
- Give each interface object a unique name, because they all share the global environment.
- Keep only R scripts in `functions/`, `ui/` and `server/`, because every file in them is sourced.
- Keep passwords and other credentials out of the repository.
