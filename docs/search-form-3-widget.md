# RH: Search Form 3 Widget

!!! info "Important"

    This widget is introduced in RealHomes Elementor Addon {== **v3.1.0** ==} (RealHomes **v5.1.0**). It is used in the [Dark demos](dark-demos-setup.md).

**RH: Search Form 3** is a modern property search form. On top of the usual search fields it adds **instant results**, one-click **quick filters**, a **live keyword search** with property suggestions, a **reset** button and a count of the filters in use.

You will find it in the Elementor panel under the **RealHomes Ultra** category. Type **"Search Form 3"** in the Elementor search box to find it quickly.

![RH: Search Form 3](images/elementor-widgets-dark/search-form-3.jpg)

!!! tip "Same fields as RH: Search Form"
    The field sections (**Property Locations**, **Property Status**, **Property Type**, **Bedrooms**, **Bathrooms**, **Min Max Price**, **Garages**, **Agency**, **Agent**, **Area**, **Lot Size**, **Keyword**, **Property ID**, **Features** and **Additional Fields**) work the same way as in the [RH: Search Form](rh-search-form-widget.md) widget. This page explains what is new in Search Form 3.

---

## Basic Settings

- **Select Search Template**: The page that shows the search results. If you leave it empty, the search page set in RealHomes Settings is used.
- **Enable Instant Results**: Show the results on the same page while visitors change the fields, without a page reload.
    - **Property Widget ID**: The **Widget ID** of the properties widget (for example **RH: Properties V18** or **V20**) that should show the results. You can copy it from that widget's **Layout** panel.
    - **Hide Submit Button**: Hide the search button, because the results update by themselves.
- **Top Fields To Display**: How many fields show in the main bar. The others go to the advanced fields. (Default: 4)
- **Advance Fields Default State**: **Collapsed**, **Open**, or **Popup** (the advanced fields open in a popup, with its own **Advance Search Popup Text**). (Default: Collapsed)
- **Show Labels**: Show a label above each field. You can hide the labels of the top fields or of the advanced fields only. (Default: Yes)
- **Drop Down List Height**: How many items a dropdown list shows before it scrolls. (Default: 5.5)

---

## Search Buttons

- **Search Button Text** and **Search Button At Bottom?**: The search button text, and whether it sits below the advanced fields.
- **Show Advance Fields Button**: Show the button that opens the advanced fields. (Default: Yes)
    - **Show Active Filters Count**: A small badge on the button with the number of fields in use. (Default: Yes)
- **Show Reset Fields Button**: A button that clears all fields. (Default: Yes)
    - **Show Only When Filters Are Set**: Hide the reset button until a visitor uses a field. (Default: Yes)
    - **Reset Text**: (Default: Reset filters)
- **Position**: Show the advance and reset buttons **Below Fields** or **Inline With Search Button**. (Default: Below Fields)

---

## Quick Filters

Quick Filters are one-click chips below the form, for example **Villa**, **For Rent** or **Miami**. A visitor presses a chip and the search runs straight away.

- **Show Quick Filters**: Turn the chips on.
- **Label**: The text before the chips. (Default: Popular:)
- **Chips**: Add one item per chip:
    - **Filter By**: Property Type, Property Status, Location, Agent, Agency or Feature.
    - Then choose the item, for example the type **Villa**.
    - **Chip Text**: Leave empty to use the item's name.
    - **Icon**: An optional icon.
- **Search On Click**: Run the search as soon as a chip is pressed. (Default: Yes)
- **Scroll Sideways On Mobile**: Keep the chips on one row that visitors swipe on phones. (Default: Yes)

---

## Live Keyword Search

In the **Keyword** section, turn on **Live Results** to show matching properties in a dropdown while the visitor types.

- **Number of Results**: (Default: 5)
- **Minimum Characters**: Results start after this many characters. (Default: 2)
- **Show Thumbnail**, **Show Price**, **Show Location & Status**: What each result shows. (Default: Yes)
- **Show "View All" Button**: Opens the search results page with all matches. Use `%s` in its text for the number of results. (Default: View all %s results)
- **No Results Text**: (Default: No properties match your keywords.)

---

## Style

In the **Style** tab, the **Form Box** section has two important options:

- **Variation**: **Default (Dark)** or **Light**. Use Light on light sections, such as inner pages and sidebars.
- **Layout**: **Default**, or **Stacked** to put every field on its own row on all devices. Stacked is best for narrow places such as a sidebar.

All colours, fonts and spacing can be changed in the other Style sections.
