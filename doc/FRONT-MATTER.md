# Front matter

Each document begins with a front-matter block, which begins and ends with three plus signs `+++` on a line of their own.
The front matter contains important properties of the document, as well as things like taxonomies (see `TAXONOMIES.md`) and the gallery or manifest (see `GALLERY.md`).
The contents of a this block are parsed as [TOML](https://toml.io/en/).
Some settings must be specified in the top-level section, that is before any other sections like `[extra]` or `[taxonomies]`.

## Mandatory

Certain entries are mandatory for all files, and not including them is an error.

* `title`: The document's title, as displayed by your browser, Atom feeds and in link previews. Must be at top-level.
* `template`: Template to use, depends on the section. Which templates should be used where is explained below. Must be at top-level.

## All pages

* `authors`: An array of author names. These are displayed in the footer, and used in Atom feeds. Must be at top-level.
* `description`: Optional, short textual description, used in social media previews and indexed by search engines. If omitted, the page's first paragraph is used instead.
* `[taxonomies]`: The page's taxonomies, including chronology and venue for events, and country for talent. Explained in their own document `TAXONOMIES.md`.
* `[extra]`: Additional section, most importantly containing the gallery (see `GALLERY.md`). Certain pages may make use of settings in this section, which are specified here `extra.some_setting`. In the file, this notation means that there is an `extra_setting` key below the `[extra]` section.
* `extra.toclevel`: If present, a table of contents is automatically inserted at the beginning. Documented in `TOC.md`.

## Event page

* `template`: Must be `event_page.html`.
* `extra.toclevel`: Not supported yet.
* `extra.city`: If present, describes the city or cities where the event venue is located. Displayed on the homepage listing (e.g. 'Warszawa, Mińska 65'), and in an event's header above its date and name. May be a single quoted string, like `"Warszawa"`, or an array of these, for example `["Gdańsk", "Sopot"]`. If the latter form is used, they will be displayed joined by slash characters: 'Gdańsk / Sopot'.
* `extra.hide_results`: Optional. If present and set to `true`, the card block will not display results. Useful for upcoming events, and past events where the match outcomes are unknown. If the card block has a predicted flag (`card(predicted=true)`), this setting has no effect and results are **always hidden**. For any other definition of card, hiding results is still controlled by this setting.
* `extra.hide_pagination`: Optional. If present and set to `true`, it disables the chronology section at the bottom of the event page. Useful in cases when there's only one known event (eg. a short-lived backyard group).
* `extra.has_video`: Optional. If present and set to `true`, listings of the event may indicate visually (with an icon) that the event page links to video content. These links are usually added in the _References_ section. Add `has_video` to indicate specifically the presence of videos from the event itself - full show (official or otherwise), recap/highlights, individual fights etc. If a listing only links to video promos and/or other material not directly recorded at the given show, skip `has_video` or set it to `false`.
* `extra.end_date`: Optional. If present, must contain a date in the format `YYYY-MM-DD` and marks the event as multi-day, ending on the day specified (inclusive). This date will be displayed on various lists containing this event. It will also be respected when displaying a "Today" section on the lists. Note that this is separate from marking the card as multi-day.
* `extra.cancelled`: Optional, defaults to false. If present and set to `true`, indicates that the event was cancelled. Such events are kept in the various lists, but might use a different presentation to indicate their cancellation status. Additionally, it changes how the event is processed for purposes of "Upcoming" and "Today" sections on event lists: it's never moved to upcoming, and will not be added to a "Today" section. It will remain in the main list as ordered by date.
* `extra.highlight`: Optional, text value. When set, **adjacent/consecutive events that also have highlight** in the list will be drawn with an extra border, giving them a visual highlight. The top of this rectangular sub-list will also have a titlebar, text pulled from the value of this setting from the latest event (which is topmost in the list).
  Highlighting only makes sense with 2 or more consecutive events, never a single one. (For an example, see PpW Najlepsza Gala w Mieście 3, WWE Road to Royal Rumble 2027 and PTW Nowe Rozdanie.)
  However, when the list is split on year headers, or event is moved into the "Upcoming" or "Today" sections, the titlebar may be applied to a run of one. Because of that, **all adjacent** events must have the same text, otherwise unexpected discontinuities might appear.

## Talent page

* `template`: must be `talent_page.html`.
* `extra.omit_career`: if present and set to `true`, skips the career match listing. Useful for non-wrestler talent.
* `extra.fold_matchlist`: if present and set to `"always"`, initially collapse the matchlist section, requiring a click on the header disclosure control.
   If absent or set to `"auto"`, collapse if the number of matches is above a configurable value.
   Finally if set to `"never"`, show matchlist in full.
* `extra.fold_crew_appearances`: similar to `extra.fold_matchlist` but for crew appearances
* `extra.skip_event_gallery`: if present and set to `true`, omit the automatically generated "Photos from Events gallery". Additionally, if a special sub-page under `g/` exists (more on that in GALLERY.md), link to that page after the regular gallery. That special page is a "Talent gallery page", and its required front matter is described below.
* `extra.rip`: optional death date, for talent who have passed away. If present, should indicate the year as string, e.g. "2024". This fact will be displayed in global talent lists and "all time roster" sections where relevant.

## Team page

* `template`: must be `team_page.html`.
* `extra.omit_career`: if present and set to `true`, skips the career match listing.
* `extra.orgs`: an array of organization abbreviations. If present, their logos are displayed in the page's header, similar to how a country flag may be displayed on a talent page.
* `extra.fold_matchlist`: if present and set to `"always"`, initially collapse the matchlist section, requiring a click on the header disclosure control.
   If absent or set to `"auto"`, collapse if the number of matches is above a configurable value.
   Finally if set to `"never"`, show matchlist in full.

## Org page

* `template`: must be `org_page.html`.
* `extra.hide_events`: if present and set to `true`, skips the event list section.
* `extra.hide_roster`: if present and set to `true`, skips the all-time roster section.
* `extra.compact_event_list`: if present and set to `true`, uses a more compact event list format, without dividing the list into per-year sections. A compact list also will not automatically produce an "Upcoming" section.

## Venue page

* `template`: must be `venue_page.html`.
* `extra.skip_event_list`: if present and set to true, prevents linking to the venue in the homepage event list. Only the city will be displayed.
* `extra.venue_names`: a map of keys from the `same-venue` chronology to quoted strings. When this venue page is linked to from the homepage listing using a different `venue` key, these titles are preferred over the page title.

## Article

* `template`: usually `article.html`, but can make use of other templates, especially `event_page.html`
* `date`: only relevant for articles using the event template. Required if the article is part of a chronology but the event's date is not included in the filename (as done for events). In this case, must specify a valid date, e.g. `date = "2026-03-11"`.

## Talent gallery page

* `template`: must be `team_page.html`
* `title` must include talent name, and text indicating it's a photo page only, e.g. `"Talent Name / Photos"` or similar
