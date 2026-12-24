# Installation

## Requirements

- PHP 8.3 or newer
- Laravel 12 or 13
- Filament 4.17.1 or newer on the 4.x line, or Filament 5.12.1 or newer
- A desktop browser for editing (keyboard, pointer, clipboard); on a touch screen 1.x reads, searches, filters and pages a sheet, editing by touch is planned

## 1. Require the package

```bash
composer require packstub/filament-spreadsheet
php artisan filament:assets
```

There are no migrations: the sheet reads and writes your own columns. The grid engine ([Tabulator](https://tabulator.info), MIT) is bundled into the package's assets, so there is nothing to install on the JavaScript side; the script and the stylesheet load only on pages that show a sheet. Run `php artisan filament:assets` again after every update of the package: Filament copies the assets into `public/`.

The config file is optional; publish it to change the defaults (rows per page, the save mode, the version column, keyboard shortcuts, date formats):

```bash
php artisan vendor:publish --tag=packstub-spreadsheet-config
```

Registering the plugin on a panel is optional too (the pages work without it): `->plugin(SpreadsheetPlugin::make())`.

## 2. Add a sheet page

A sheet lives on a page. `SpreadsheetResourcePage` sits next to a resource's list and takes the resource's query and abilities; `SpreadsheetPage` is a standalone panel page with its own `query()`. Both ask for one method, `spreadsheet()`. [Your first sheet](first-sheet.md) walks through the resource page; [A sheet outside a resource](standalone.md) through the other.

## 3. Configuration

`config/packstub-spreadsheet.php`:

| Key | Default | What it does |
| --- | --- | --- |
| `per_page` | `100` | Rows per page a sheet opens with (`perPage()` on a definition wins) |
| `per_page_options` | `[25, 50, 100, 200, 500, 1000]` | The sizes the page-size control offers (`perPageOptions()` on a definition wins; sizes above `max_per_page` are left out) |
| `max_per_page` | `1000` | The most rows a page may hold, whatever the browser asks for |
| `max_rows_per_save` | `2000` | The most rows (updates + creates + deletes) one Save may carry; a paste past the last row stops creating rows there |
| `save_mode` | `all_or_nothing` | `all_or_nothing` or `per_row` (see [Saving](saving.md)); any other value throws |
| `version_column` | `updated_at` | The attribute compared before a row is written; `null` turns the check off |
| `confirm_leave` | `true` | Ask before leaving the page with unsaved changes |
| `frozen_first_column` | `false` | Pin the first column while scrolling sideways (Tabulator warns a pinned column beside the row numbers can misbehave with range selection) |
| `filters_layout` | `dropdown` | Where the filters are: `dropdown` behind a funnel button, `toolbar` inline, `above` the grid (`filtersLayout()` on a definition wins) |
| `row_height` | `32` | Pixels |
| `keybindings` | `[]` | Overrides: `save`, `fill_down`, `undo`, `redo`, `add_row`, `cut` as `mod+s`-style strings (`mod` is Ctrl or ⌘) |
| `date_format` | `Y-m-d` | PHP format a date cell shows (`format()` on a column wins) |
| `datetime_format` | `Y-m-d H:i` | PHP format a date-time cell shows |
| `first_day_of_week` | `1` | The day the filters' calendars start the week on: `1` Monday, `0` Sunday |
| `decimal_separator` | `null` | The decimal mark a typed or pasted number with one separator is read by (`0,125`): `null` follows `app()->getLocale()`, or `','` / `'.'` |
