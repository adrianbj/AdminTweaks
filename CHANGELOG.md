# Changelog

## 1.5.3

- EditFieldLinks: the field edit tooltip no longer covers a checkbox. A checkbox with a header has the tooltip on the header only (it was also on the checkbox's own label, where it appeared over the checkbox and took the click). A checkbox with no header keeps it on the label, now shown above the label.

## 1.5.2

- PageFieldEditLinks: a single select or radios field keeps its choice when the page made with "New" isn't among its options, as when the page was left unpublished. The field was left with nothing chosen, and saving would have emptied it.
- PageFieldEditLinks: a page made with "New" and left unpublished is no longer put into a field that doesn't allow unpublished pages. ProcessWire drops such a page when the page being edited is saved, and empties a single-value field without saying so; the field now stays as it was, with a line under the "New" link saying the page was created and needs publishing before it can be chosen. A field that allows unpublished pages still gets it.
- PageFieldEditLinks: the "New" link's permission check asks what the add screen will: whether the user may create a page of the field's template under its parent, or, with only a template set, has page-create for that template (it asked for page-add, the right to add children). A field's single template is also found when it is set under "template_ids".
- PageFieldEditLinks: only a page editor left open in the "New" modal counts as the page created, and the choices to put back after the field reloads are used only for that reload, so a reload that never answers can't bring them back later.
- PageFieldEditLinks: choosing a new page in a single page list select triggers the field's change event, and a plain multiple select keeps its options in order.

## 1.5.1

- PageFieldEditLinks: the "New" link on a sortable multiple select (AsmSelect) keeps the pages already chosen. It left only the new page selected, having read asmSelect's own add dropdown as the field's value. A page removed from the field before using "New" also stays removed: the field reloads with its saved choices, and those are now replaced by what was chosen in the editor, for multiple selects and checkboxes alike.

## 1.5.0

- New tweak, Inputfields › PageFieldEditLinks, based on [AdminPageFieldEditLinks](https://github.com/thetuningspoon/AdminPageFieldEditLinks) and AdminModalception by Mike Spooner and macrura: edit links on the pages selected in a Page field, opening the page editor in a modal, and a "New" link that creates a page in a modal and adds it to the field. Both are turned on per Page field, on its Input tab, and a modal opened from inside a modal fills the window. It reads AdminPageFieldEditLinks' field settings (`editLinks`, `newPageLink`, `newPageParent`), so fields set up for that module keep working, and it does nothing until that module is uninstalled. The links are built in the page editor, and a new page's id and title are read from the modal it was created in, so the tweak needs no endpoint of its own. The "New" link only shows to someone who may add a page under the field's parent.

## 1.4.0

- New tweak, General › StickyTabs: tab bars (page edit, templates, fields, and any other WireTabs) stay pinned below the masthead while scrolling, and each tab keeps its own scroll position; switching tabs with the bar pinned keeps it pinned. The bar sits below the masthead when the theme keeps the masthead in view (Konkat's is sticky), and at the top of the window otherwise. With FloatingSave, the pinned Save button sits in this bar.

## 1.3.0

- New tweak, PageEdit › FloatingSave, based on [FloatingPageSave](https://github.com/dlzi/FloatingPageSave) by Daniel Zilli: once the page editor's header scrolls away, its Save button (ProcessWire's copy, with its Save + Exit/View menu) is pinned to the top right of the window, centered in the sticky tab bar. It moves the existing button rather than adding another, and works over a full-width form, where there's no margin beside it.

## 1.2.3

- AsmSearchBox: the open list shows above the fields below it. The admin theme puts each field's content at `z-index: 2`, so later fields covered it; the field holding the open list is raised, as the theme does for selectize.
- AsmSearchBox: clicking the search box after choosing an option reopens the list. It opened only on focus, and the box keeps focus after a choice.

## 1.2.2

- CheckAllCheckboxes builds its button's icon as an element instead of setting `innerHTML`, so it works under a Content-Security-Policy that requires Trusted Types (`require-trusted-types-for 'script'`).

## 1.2.1

- `Tweak::enable()` runs once when a tweak is turned on, in the settings or on install. ColumnBreak creates its `aos_column_break` field there, instead of on whichever admin request came first after the tweak was turned on.

## 1.2.0

- AsmSearchBox, CheckAllCheckboxes, ColumnBreak, and PageListSelectUnselectRestore load their CSS and JS only on admin pages with the fields they change, instead of on every admin page. `Tweak::addAssets()` loads a tweak's files from a render hook; in an ajax request, such as a repeater item loading, it puts the tags in the markup.
- BypassTrash, ColumnBreak, EditFieldLinks, and PrevNextPage no longer load the page named by `?id=` on every admin request; they use the page being edited, only when one is.
- NonSuperuserTrash: the Trash action asks for confirmation, as BypassTrash's Delete does. It had none, because the confirmation script only loaded for superusers.

## 1.1.2

- ColumnBreak's divider line, CheckAllCheckboxes' button, and AsmSearchBox's highlighted result use the admin theme's main color (`--pw-main-color`) instead of a fixed green; the highlighted result is a tint of it, so its text stays readable.

## 1.1.1

- ColumnBreak: the columns meet edge to edge, like ProcessWire's own side-by-side fields, with no gap and no offset at the top. The divider is a grab area over the shared border, which shows a thin line on hover and while dragging.

## 1.1.0

- A setting puts each CSS and JS file's modification time in its name (`Name.1792537113.js`) instead of `?v=`, for CDNs that ignore query strings. It needs a rewrite rule in `.htaccess`, given in the setting and the README.

## 1.0.0

First release, from RockAdminTweaks 1.13.1 with 13 of its 21 tweaks.

- Only enabled tweaks are loaded, without scanning the tweak folders on every admin request.
- A tweak that fails to load or throws an error is skipped and logged, instead of breaking the admin, and `$config->adminTweaksDisabled` turns every tweak off.
- Settings are grouped by folder, and saved by ProcessWire's own settings form.
- Installing enables every bundled tweak.
- No form for creating site tweaks.
- Two tweaks with the same name are refused instead of being a fatal error.
- `AdminTweaks::assetUrl()` is hookable.
- Installing copies the enabled tweaks from RockAdminTweaks, and site tweaks written for it keep working.
- ColumnBreak and EditFieldLinks: repeater pages, checkbox fields, and repeater fields are recognized again.
- AsmSearchBox: no more errors after choosing or removing an item.
- PrevNextPage and PageListSelectUnselectRestore: page titles are escaped.
- BypassTrash: the Delete action checks that the page can be deleted.
- Plain JavaScript, with no bundled libraries:
  - AsmSearchBox has its own search box in place of select2.
  - ColumnBreak has its own draggable divider in place of Split.js, and keeps the saved sizes.
  - PageListSelectUnselectRestore sets the restored title as text, not HTML.
  - CopyFieldNames uses the Clipboard API.
