# Single Property Landing Widgets

!!! info "Important"

    These widgets are introduced in RealHomes Elementor Addon {== **v3.1.0** ==} (RealHomes **v5.1.0**). They are used in the [Dark Single Property](dark-demos-setup.md) demo.

The **Landing Single** widgets help you build a beautiful landing page for **one property**. The page tells the property's story as the visitor scrolls: a big hero, a photo walk, the rooms, the view, floor plans, amenities and the neighbourhood.

You will find these widgets in the Elementor panel under the **RealHomes Ultra** category. Type **"Landing"** in the Elementor search box to see them quickly.

| Widget | What It Shows |
| --- | --- |
| [RH: Landing Single Hero](#rh-landing-single-hero) | The first screen with the property title, price, facts and buttons |
| [RH: Manifesto](#rh-manifesto) | A large statement about the property with small inline photos |
| [RH: Landing Single Gallery Walk](#rh-landing-single-gallery-walk) | Photos that move sideways as the visitor scrolls |
| [RH: Landing Single Room Stack](#rh-landing-single-room-stack) | Room cards that stack on top of each other while scrolling |
| [RH: Landing Single Window Reveal](#rh-landing-single-window-reveal) | A photo that opens from a small window to full screen |
| [RH: Landing Single Floor Plans](#rh-landing-single-floor-plans) | Floor plans in tabs, with room sizes |
| [RH: Landing Single Amenities](#rh-landing-single-amenities) | A list of amenities with a photo on hover |
| [RH: Landing Single Nearby Places](#rh-landing-single-nearby-places) | Nearby places with travel times and a map |

---

## Before You Start

- Open the page with **Edit with Elementor**.
- For the best result, set the page template to **Elementor Full Width**.
- Add each widget inside a full-width container with no padding, so the widget can use the whole screen.

!!! tip "Animations and accessibility"
    All animations in these widgets are skipped for visitors who turned on **reduced motion** in their device settings. They see the same content without movement. Every widget also works on tablets, phones and RTL websites.

!!! tip "Sticky header"
    Some widgets "pin" (stick) to the screen while scrolling. If your website has a sticky header, use the **Pinned Top Offset**, **Stack Top Offset** or **Sticky Top Offset** option in the widget to keep space for the header.

---

## RH: Landing Single Hero

The first section of the landing page. It shows the property title, location, price, key facts and two buttons on a large photo.

**Hero Layout** – choose one of three designs:

- **Hero 1: Full Image** – one large photo behind the content.
- **Hero 2: Image Strips** – one photo cut into vertical strips that slide in and move at different speeds while scrolling. Set the **Number of Strips** and the **Gap Between Strips**.
- **Hero 3: Stories Slideshow** – several photos that change automatically, with small progress tabs like social media stories. Set the **Seconds Per Slide** for each slide.

**Main options:**

- **Media** – the hero image (or the slides for Hero 3) and the image position.
- **Content** – badge, location, title, title accent (shown in the accent style) and a short lead text.
- **Price & Facts** – price label, prefix, price and suffix, plus a list of facts such as bedrooms, bathrooms and area. Each fact has a label, value and unit.
- **Buttons** – a main button and a second button with their links.
- **Motion** – entrance and scroll animations.
- **Top Spacing** – keeps space at the top, useful when your header is transparent.

---

## RH: Manifesto

A large statement about the property, with small photos placed inside the text and an optional blueprint drawing beside it.

**Main options:**

- **Statement** – your text. Type `{image}` where you want a small photo to appear inside the sentence. Photos are used in the order you add them under **Inline Images**.
- **Accent Words** – comma-separated words from the statement to show in the accent colour.
- **Credits** – short label and value pairs, for example *Architect – Studio Nord*.
- **Link** – an optional link with an icon.
- **Visual** – choose a **Blueprint Drawing** (drawn on screen) or a **Custom Image**. You can also add a caption.
- **Layout** – place the visual on either side, and set the width of the text column.

---

## RH: Landing Single Gallery Walk

A photo gallery that moves sideways while the visitor scrolls down, like walking past pictures on a wall.

**Main options:**

- **Heading** – eyebrow text, title, title accent and an optional hint (for example *"Scroll to explore"*).
- **Photos** – add photos with a caption and a shape for each one.
- **Open In Lightbox** – click a photo to see it in full screen.
- **Display Captions / Numbers / Counter & Progress** – show or hide these details.
- **Scroll Mode:**
    - **Pinned Scroll** – the gallery sticks to the screen and moves sideways while scrolling (on larger screens).
    - **Swipe** – visitors swipe or drag the photos sideways.
- **Photo Drift** – photos move slightly inside their frames for a depth effect.

On mobile phones the gallery always uses swipe.

---

## RH: Landing Single Room Stack

Shows the rooms of the property as cards. While scrolling, each new card slides over the previous one, which shrinks and dims a little.

**Main options:**

- **Heading** – eyebrow, title, title accent and description.
- **Rooms** – add one card per room with an image, title, size, description and features (one feature per line).
- **Display Number / Display Features** – show or hide the room number and the features list.
- **Stack Top Offset** – where the first card sticks on the screen.
- **Stack Step** – how much of each covered card stays visible.
- **Covered Card Shrink / Dim** – how much a covered card shrinks and darkens.
- **Image Position** – image beside the text or above it.

---

## RH: Landing Single Window Reveal

Starts with a photo inside a small window. As the visitor scrolls, the window opens until the photo fills the whole screen. Great for showing the view from the property.

**Main options:**

- **Content** – the image, eyebrow, title, title accent and the text after the accent.
- **Caption** – a caption title and text that fade in once the window is fully open.
- **Effect** – **Opening Window** (the window opens while scrolling) or **Static Image** (a plain full-width photo, no animation).
- **Scroll Length** – how much scrolling the opening takes.
- **Start Window** – the starting size (top/bottom and side inset), corner radius and zoom of the window.
- **Fade Out Title** – the title fades away as the window opens.

---

## RH: Landing Single Floor Plans

Shows floor plans in tabs, one tab per floor, with the total area and a list of rooms.

**Main options:**

- **Floors** – add one item per floor:
    - **Tab Title** – for example *Ground Floor*.
    - **Floor Plan** – an image or an **SVG** file.
    - **Total Area** and its label.
    - **Rooms** – one room per line as `Name | Size`, for example `Kitchen | 420 sq ft`.
- **Draw Plan Lines** – when you use an SVG file, its lines draw themselves on screen. Image files fade in.
- **Open Plans In Lightbox** – adds a full-screen button to each plan.
- **Tabs Position** and **Area Details Position** – arrange the tabs and the room list around the plan.

!!! tip "Use SVG floor plans"
    SVG files stay sharp at any size and follow the **SVG Colours** in the Style tab, so they match your design.

---

## RH: Landing Single Amenities

A list of amenities. When the visitor moves the mouse over an amenity, a photo of it appears beside the pointer.

**Main options:**

- **Heading** – eyebrow, title, title accent and description.
- **Button** – an optional button, for example to download a brochure. Turn on **Download Link** to make the browser save the file. Use **Note** for a small text under the button, such as the file size.
- **Amenities** – add a title, description, icon and **Hover Photo** for each amenity.
- **Display Photo On Hover** and **Tilt Photo** – show the photo on hover and turn it by a small random angle.
- **Heading Position** and **Sticky Heading** – place the heading beside the list and keep it in view while the list scrolls.
- **List Columns** – the number of columns.

---

## RH: Landing Single Nearby Places

Shows the places near the property (beach, school, airport, city…) with their travel time, and a map.

**Main options:**

- **Property Location:**
    - **Current Property** – uses the map location of the property shown on this page.
    - **Custom Coordinates** – enter the latitude and longitude yourself.
- **Places** – add a name, a short name for the map, the travel time, travel mode text (for example *by car*), an icon and the coordinates. Places without coordinates appear only in the list.
- **Map Type:**
    - **Illustrated** – a drawn map with the places around the property. **Distance Scale → Compressed** keeps far places on the map too. You can add distance rings, a dot grid or a background image.
    - **Live Map** – a real map from the map service set in **RealHomes ➤ Settings ➤ Maps** (OpenStreetMap, Google Maps or Mapbox). You can also show routes.
