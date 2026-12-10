# RH: Properties Map Widget

!!! info "Important"

    This widget is introduced in RealHomes Elementor Addon {== **v3.1.0** ==} (RealHomes **v5.1.0**). It is used on the **Half Map** page of the [Dark demos](dark-demos-setup.md).

**RH: Properties Map** shows properties as price pins on a map. Put it beside a properties listing to build a **half map** page: the map follows the listing's pages, sorting and live search, and the cards and pins highlight each other.

You will find it in the Elementor panel under the **RealHomes Ultra** category. Type **"Properties Map"** in the Elementor search box to find it quickly.

![RH: Properties Map on a half map page](images/elementor-widgets-dark/properties-map.jpg)

---

## Before You Start

- The map uses the map service set in **RealHomes Settings ➤ Maps**. OpenStreetMap works without a key. For **Google Maps** or **Mapbox**, add the key first: [Google Maps](google-maps-setup.md), [Mapbox](mapbox-setup.md).
- Each property needs a location on the map. Properties without one are left out of the map.

!!! tip "How to build a half map page"
    1. Add a container with two columns.
    2. In the first column, add **RH: Search Form 3** (optional), **RH: Properties Top Bar V2** (optional) and **RH: Properties V18** or **RH: Properties V20**.
    3. In the second column, add **RH: Properties Map**.
    4. Turn on **Stay In View While Scrolling** in the map's **Layout** section, so the map stays on screen while the visitor scrolls the cards.

    Leave **Show** set to **Properties Of A Listing On The Page**, and the map connects to the listing by itself.

---

## Map

- **Map Service**: **Auto** uses the service set in RealHomes Settings. Google Maps and Mapbox appear here once their keys are added. (Default: Auto)
- **Map Style**: **As Set In RealHomes Settings**, **Match Design Variation**, **Dark**, **Light**, or **Custom** (Google Maps only, with a **Google Maps Style JSON** box).
- **Closest Zoom When Fitting**: The map zooms to fit all pins, but never closer than this. (Default: 15)
- **Zoom With Mouse Wheel**: (Default: Yes)
- **Group Nearby Pins**: Pins that are close together join into one circle with a number. Use **Grouping Distance** to set how close. (Default: Yes)

---

## Properties

- **Show**:
    - **Properties Of A Listing On The Page**: The map shows the properties of a properties widget on the same page, and follows its pagination, sorting and live search. (Default)
    - **Own Query**: The map runs its own query. Then you can set **Number Of Properties** (Default: 50), **Featured Properties Only** and **Follow Search Results**.
- **Properties Widget ID**: The **Widget ID** shown in the **Layout** section of **RH: Properties V18** or **V20**. Leave it empty to use the first listing on the page.
- **Link Pins With Cards**: Pointing at a card highlights its pin, and the other way round. (Default: Yes)
    - **Move Map To Hovered Property**: The map moves to show the pin of the card under the mouse. (Default: Yes)
    - **Bring Card Into View On Pin Click**: Clicking a pin scrolls its card into view. (Default: Yes)

---

## Pins & Card

- **Pin Shows**: **Short Price** (for example $1.2M), **Full Price**, **Property Type** or **Dot Only**. (Default: Short Price)
- **Mark Featured Properties**: Featured properties get a highlighted pin. (Default: Yes)
- **Property Card On Pin Click**: Clicking a pin opens a small card with the photo, title and price. Without it, a pin goes straight to the property page. (Default: Yes)
- **Bedrooms, Bathrooms & Area**: Show these on the small card. (Default: Yes)

---

## Layout

- **Height**: The map height.
- **Stay In View While Scrolling**: Keep the map on screen while the page scrolls. Use **Offset From Top** to leave space for a sticky header.
- **Zoom Buttons** and **Show All Button**: The **+ / −** buttons, and a button that fits all pins on the map again. (Default: Yes)
- **Buttons Position**: The side of the map for these buttons.
- **Map Button On**: On small screens the map is hidden and a floating **Map / List** button switches between the map and the cards. Choose where this happens: **Nowhere (Always Show The Map)**, **Tablets & Phones** or **Phones**. (Default: Tablets & Phones)
- **Map Button Text**, **List Button Text** and **No Properties Text**: Texts you can change.

All colours of the pins, clusters, card and buttons can be changed in the **Style** tab.
