# Iprof

> **API reference:** [Iprof on the docs site](https://jacket.matteopolak.com/api/Iprof) has every declaration with its signature, examples and source link.

A frame profiler with a text report and an optional overlay.

As a metaprogram plugin (`+Iprof`) it adds zones to your procedures for you. In manual mode
(`MANUAL_MODE = true`) you name the zones and open and close each one yourself:

1. Import the module as a client in manual mode. Pass `USE_GRAPHICS = false` to leave out the overlay.
2. Give each zone a slot in `zones` (there are 2048): set its `name` and `initted = true`. A zone that
   is not initted is refused at run time and left out of reports.
3. Wrap the code in `zone_begin(index)` and `zone_end()`. Zones nest, and a zone may nest in itself.
4. Call `update(true)` once per frame. It closes the frame and files the times away.
5. Read the result with `create_report()`, then `log_text_report(report)` or `save_csv_report(report, path)`.

Zones, the open-zone stack and the history are process globals, so zones cannot be opened from
several threads.

```jai,skip_on(wasm)
#import "Iprof"(IMPORT_MODE = .CLIENT, MANUAL_MODE = true, USE_GRAPHICS = false, DO_HISTORY = false);

ZONE_FRAME :: 0;
ZONE_WORK :: 1;

main :: () {
    zones[ZONE_FRAME].name = "frame";
    zones[ZONE_FRAME].initted = true;
    zones[ZONE_WORK].name = "work";
    zones[ZONE_WORK].initted = true;

    for 1..3 {
        zone_begin(ZONE_FRAME);
        zone_begin(ZONE_WORK);
        zone_end();
        zone_end();
        update(true);
    }

    report := create_report();
    assert(report.records.count == 2);
    log_text_report(report);
}
```

## Import

```jai
#import "Iprof";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `IMPORT_MODE` | `Import_Mode.METAPROGRAM` | `.METAPROGRAM` profiles the program that imports it; `.CLIENT` is for a program that reports to a profiler. |
| `MANUAL_MODE` | `false` | Zones are started and stopped by hand, with no automatic ones. |
| `USE_GRAPHICS` | `true` | Includes the graphical report. |
| `DO_HISTORY` | `true` | Keeps the history of each value across frames. |

## Types

| Name | Summary |
| --- | --- |
| `Config` | How the overlay draws: the callbacks that draw text, rectangles and lines, the sizes of the font, and the colours. |
| `GraphLocation` | Where a graph sits on screen: origin and size. |
| `Import_Mode` | How the module is imported. |
| `Report` | The table `create_report` builds: a title, column headers and one row per zone. |
| `Report_Mode` | What a report shows for each zone: time spent in the zone itself, time including its callees, call counts, or the call graph. |
| `Zone` | A named piece of code to time. |

## Constants

| Name | Summary |
| --- | --- |
| `MAX_DEPTH` | The deepest nesting of zones that is tracked. |
| `NUM_HEADER` | How many header cells a report has: a name column and the `NUM_VALUES` value columns. |
| `NUM_VALUES` | How many value columns a report row has. |
| `prepend_main` | The code the plugin puts at the start of `main`. |

## Procedures

| Name | Summary |
| --- | --- |
| `add_hook` | Adds a call to the user's hook next to Iprof's own at a point in the program's life. |
| `add_source` | Adds the profiling runtime to the program being compiled. |
| `Automatic_Zone` | Opens a zone for the rest of the enclosing procedure. |
| `Automatic_Zone_Guarded` | Opens zone `index` and closes it when the procedure returns, unless a profiler call is already running. |
| `before_intercept` | Asks the compiler to send procedure bodies to the plugin. |
| `create_report` | Builds a report of the frames recorded by `update`: one row per zone, in the current `Report_Mode`. |
| `draw` | Draws the report as an overlay with its top left corner at `x, y`, using the callbacks in `config`. |
| `draw_graph` | Draws the history graph of the selected zone inside the given rectangle. |
| `finish` | Does nothing; the work happens in `message` and when the plugin shuts down. |
| `get_current_graph_scaling` | The graph scale in use for the current report mode. |
| `get_plugin` | Creates the metaprogram plugin that `+Iprof` loads. |
| `get_value` | The smoothed value at the profiler's current smoothing speed. |
| `graph_select_sample` | Shows the frame the mouse is over in the graph. |
| `init` | Reads the plugin options (`-csv`, `-min_size`, `-modules`) and prepares the plugin. |
| `init_runtime` | Starts the clock and the zone tables. |
| `log_text_report` | Logs a report as text: a title line, a header, then one line per zone with its self time and hierarchical time in milliseconds, its call count and its heat. |
| `message` | Handles one compiler message: instruments the procedure bodies that are big enough. |
| `move_cursor` | Moves the highlighted row by `num` rows. |
| `Prepend_To_Main` | Starts the profiling runtime at the top of `main`. |
| `save_csv_report` | Writes a report to `filename` as CSV: the command line, then `name,self (ms),hier (ms),calls` per zone. |
| `select` | Opens the call graph of the zone under the cursor. |
| `select_parent` | Moves the selection to the parent of the selected zone in the call graph. |
| `set_cursor` | Moves the overlay's highlighted row to row `num`. |
| `set_cursor_screen_coordinates` | Tells the overlay where the mouse is, so it can highlight the row under it. |
| `set_report_mode` | Picks what the report and overlay show for each zone. |
| `update` | Folds `new_value` into a smoothed value, one factor per smoothing speed. |
| `update_history` | Files a node's totals for the frame into its smoothed history. |
| `zone_begin` | Opens the zone in slot `zone_index` of `zones` (manual mode). |
| `zone_end` | Closes the zone most recently opened with `zone_begin`. |

---

Generated from [`stdlib/Iprof/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Iprof/module.jai) and its doc comments. Fix the source, not this page.
