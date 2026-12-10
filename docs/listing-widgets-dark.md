# Property Listing Widgets (Dark)

!!! info "Important"

    These widgets are introduced in RealHomes Elementor Addon {== **v3.1.0** ==} (RealHomes **v5.1.0**). They are used in the [Dark demos](dark-demos-setup.md).

These widgets show your properties, property types and locations: on the home page, on listing and search pages, and on half map pages.

You will find them in the Elementor panel under the **RealHomes Ultra** category. Type the widget name in the Elementor search box to find it quickly.

| Widget | What It Shows |
| --- | --- |
| [RH: Properties V18](#rh-properties-v18) | Property cards as a carousel, grid or list, with a quick view popup |
| [RH: Properties V19](#rh-properties-v19) | One or more featured properties as large spreads |
| [RH: Properties V20](#rh-properties-v20) | Vacation rental cards with photo slides, ratings and flags |
| [RH: Properties Top Bar V2](#rh-properties-top-bar-v2) | Result count, sorting, grid / list switch and a map popup above a listing |
| [RH: Property Hero Slider](#rh-property-hero-slider) | A full-screen slider of featured properties |
| [RH: Browse Index](#rh-browse-index) | Property types, statuses, features or agents as a large word index |
| [RH: City/Location V2](#rh-citylocation-v2) | Location tiles in a mosaic or grid |
| [RH: Live Counts](#rh-live-counts) | Live numbers, such as properties for sale or for rent |
| [RH: Marquee](#rh-marquee) | Property types or locations scrolling across the screen |
| [RH: Favourite Properties Button](#rh-favourite-properties-button) | A heart button with the number of saved properties |

!!! tip "Design Variation"
    Most of these widgets have a **Design Variation** option: **Default (Dark)** for dark sections, and **Bright** for light sections such as listing pages.

!!! tip "Animations and accessibility"
    Animations are skipped for visitors who turned on **reduced motion** in their device settings. Every widget works on tablets, phones and RTL websites.

---

## RH: Properties V18

The main property listing of the Dark demos. It shows property cards as a **Carousel**, **Grid** or **List**, and can open each property in a **quick view popup**.

![RH: Properties V18](images/elementor-widgets-dark/properties-v18.jpg)

### **Layout**

- **Layout**: **Carousel**, **Grid** or **List**. (Default: Carousel)
- **Design Variation**: **Default (Dark)** or **Bright**. The quick view popup follows it.
- **Columns** (Grid), **Card Width** (Carousel) and **Gap**.
- **Carousel options**: **Snap To Cards**, **Drag To Scroll** (with a mouse; touch swiping always works) and **Bleed Past Edges** (the carousel runs to the screen edges).
- **Widget ID**: Shown at the bottom of this section. Copy it into a search form, a map or a top bar to connect them to this listing.

### **Query**

- **Number Of Properties** (Default: 6), **Offset**, **Order By** (Date, Price, Menu Order, Random) and **Order**.
- **Featured Properties**: **Featured Only** or **Hide Featured**.
- **Display Properties for Agent/Agency Single Page**: On an agent or agency page, show only their properties.
- **Apply Search Parameters**: Turn on for a search results page, so the listing follows the search form.
- **Pagination** (Grid and List only):
    - **Type**: **Simple** (reloads the page), **AJAX** (changes the listing in place) or **Load More (AJAX)** (adds the next page under the current one).
    - **Load On Scroll**: Load the next page when the visitor reaches the button. **Pages Loaded On Scroll** stops it after a few pages, so the footer can be reached. (Default: 3)
    - **Display Progress**: A line such as "Showing 6 of 24 properties".

### **Heading**

- **Eyebrow**, **Title**, **Title Accent** and **Subtitle**.
- **Update With Search Results**: When a search form with instant results is connected, the title shows the search, for example "12 homes match". Use `%count%` for the number and `%keyword%` for the typed keyword.
- **Display Search Tags**: Removable tags for every active search filter, with a **Clear All** button.

### **Card**

- **Photos**: **Thumbnail** (featured image) or **Slides** (visitors swipe through the photos on the card).
- **Status Tag**, **Favourite Button**, **Compare Button** (with **Reveal On Hover**), **View Details Pill**, **Price** (with **Show Old Price**), **Address** (with **Open Map on Address Click**) and **Excerpt**.
- **Title & Price Layout**: **Auto**, **Side By Side**, **Price Below Title** or **Price Above Title**.
- **Meta**: Choose the meta items (bedrooms, bathrooms, area…), with or without labels.
- **View All Tile**: A last tile that links to all properties.

### **Quick View Popup**

- **Enable Popup**: Open the property details in a popup instead of going to the property page. **Ctrl/Cmd + click** still opens the page.
- **Opened By**: **View Details Pill**, **Card Image** or both.
- **Load Content**: **On Demand** (details load when the visitor points at a card, so the page stays light) or **With The Page**.
- Choose what the popup shows: **Gallery**, **Meta**, **Features**, **Price Details** (vacation rentals), **Property ID**, **Favourite**, **Compare** and **Copy Link** buttons, a **Secondary Button** (for example "Schedule a viewing") and the **Details Button**.

---

## RH: Properties V19

Shows featured properties as large **spreads**: a big photo beside the title, details, a small gallery strip and a button. It is great for a "Featured property" section on the home page.

![RH: Properties V19](images/elementor-widgets-dark/properties-v19.jpg)

- **Query**: **Featured Only** by default. **Number Of Properties** (Default: 1). Each property gets its own spread.
- **Layout Style**: **Open Spread** or **Card** (each property in a bordered panel, with a counter such as 01 / 05).
- **Media Position**: **Before Text**, **After Text** or **Alternate** (changes side for every other property).
- **Property Height**: **Fit Content**, **Screen Height** or **Custom**.
- **Content**: **Badge** (custom text, status or type), **Eyebrow**, **Accent Word** of the title, **Excerpt**, **Specs**, **Gallery Strip**, **Price** and **Button**.
- **Motion**: **Media Parallax**, **Magnetic Button**, **Reveal On Scroll** and **Stack On Scroll** (with Screen Height, the properties pile up on each other while scrolling).

---

## RH: Properties V20

The property cards of the **Dark Vacation Rentals** demo. Cards show photo slides, the location, rating and reviews, a price per night and small flags such as **Instant book**.

![RH: Properties V20](images/elementor-widgets-dark/properties-v20.jpg)

- **Layout**: **Grid**, **List** or **Carousel**, with **Design Variation**, **Columns** and **Entrance Animation**.
- **Query**: The same options as [RH: Properties V18](#rh-properties-v18), including **Apply Search Parameters**.
- **Pagination**: **None**, **Numbers**, **Numbers (AJAX)** or **Load More (AJAX)**. (Default: Load More)
- **Heading**: The same live search heading and search tags as V18.
- **Card**:
    - **Display**: **Slides** or **Thumbnail**.
    - **Badge**: **Property Label, Else Featured**, **Featured Only**, **Property Status** or **None**. (Featured text default: Guest favourite)
    - **Place**: **Location With Parent**, **Location Only**, **Address** or **None**.
    - **Rating** and **Review Count**, **Excerpt**, **Price**, and the favourite and compare buttons.
- **Meta**: Choose the meta fields, for example guests, bedrooms and bathrooms.
- **Flags**: **Instant Booking Flag**, and **Feature Flags** for chosen property features (for example "Pool"). **Most Flags Per Card** (Default: 2).

---

## RH: Properties Top Bar V2

A bar above a property listing with the **result count**, a **sort** dropdown, a **grid / list** switch, a **Filters** button and a **map** button.

![RH: Properties Top Bar V2](images/elementor-widgets-dark/properties-top-bar-v2.jpg)

- **Properties Widget ID**: The **Widget ID** of the RH: Properties V18 or V20 widget this bar controls. Leave it empty to use the first one on the page.
- **Result Count**: Texts with `{range}` and `{total}`, for example "Showing 1–6 of 24 properties".
- **Filters Button**: Opens a sidebar (for example an **RH: Sidebar** or a search form) as a drawer on small screens. Add the sidebar's CSS ID in **Filters Sidebar CSS ID** and choose the devices in **Show On**.
- **Sorting**: The sort dropdown, with an option to **Include Title A–Z / Z–A**.
- **Grid / List Switch**: Changes the listing's layout.
- **Map Popup**: A **Map view** button that shows the listed properties on a map in a popup.

---

## RH: Property Hero Slider

A full-screen slider of properties for the top of the home page. Every slide shows a large photo with the property title, location, meta, price and a button, and the slides change with a smooth effect.

![RH: Property Hero Slider](images/elementor-widgets-dark/hero-slider.jpg)

- **Slides**: Choose properties by hand, or leave it empty to show the **Number Of Latest Properties**. (Default: 5)
- **Content**: **Kicker** text, **Accent Words** in the title, **Status & Type**, **Slide Number**, **Location**, **Property Meta**, **Price**, **Button**, **Navigation**, **Counter** and **Thumbnails**.
- **Slider**:
    - **Transition Styles**: The effect between slides. Add more than one to mix them.
    - **Autoplay** with **Slide Duration**, and a **Pause Button**.
    - **Pointer Parallax**: The photo moves a little with the mouse.
    - **Use As Section Background**: The slider fills its container behind the other content, for example a heading and a search form.

---

## RH: Browse Index

Shows property types (or statuses, features or agents) as an index of large words with counts. A photo appears when the visitor points at a word. On narrow screens it becomes a list with thumbnails.

![RH: Browse Index](images/elementor-widgets-dark/browse-index.jpg)

- **Header**: **Eyebrow**, **Title**, **Title Accent** and an **All Link** (for example "All 120 homes").
- **Items**:
    - **Source**: Property Types, Property Features, Property Statuses or Agents. (Default: Property Types)
    - **Items To Show**: **Automatic** or **Choose Manually**.
    - **Order By** (Number Of Properties, Name, Date Added), **Number Of Items** (Default: 6), **Top Level Only** and **Hide Items Without Properties**.
- **Display**: **Layout** (**Words, Rows When Narrow**, **Always Words** or **Always Rows**), **Header Position**, **Separator**, **Count**, **Starting Price** (for example "from $450,000") and **Thumbnail**.
- **Hover Photo**: **Display Photo On Hover**, **Caption** and **Random Tilt**.

---

## RH: City/Location V2

Shows locations as photo tiles in a **Mosaic** (big and small tiles) or a **Grid**. Each tile can show the number of properties and even the **live weather**.

![RH: City/Location V2](images/elementor-widgets-dark/city-v2.jpg)

- **Locations**:
    - **Source**: **Choose Locations** (add each location with its own photo) or **Automatic**.
    - In Automatic mode: **Locations to Show** (All, Top Level Only, Inside a Location), **Exclude Locations**, **Order By**, **Number of Locations** and **Hide Empty Locations**.
- **Layout**: **Mosaic** or **Grid**, **Large Tile Position** (Alternate, Start, End), **Columns** and **Mobile Columns**.
- **Tile Content**: **Parent Location**, **Properties Count** (Default text: "%s stays"), **Tag** and **Arrow**.
- **Live Weather**: Shows the current weather of each location, in **Celsius** or **Fahrenheit**, updated every 15 minutes to 3 hours.
- **Link To**: **Location Page**, **Search Results** or **No Link**.

---

## RH: Live Counts

Shows live numbers from your website, for example **properties for sale**, **for rent** and **agents**. The numbers count up when they scroll into view.

![RH: Live Counts](images/elementor-widgets-dark/live-counts.jpg)

- **Counts**: Add one item per number, with its label. **Count** can be:
    - the **number of posts**, for example all properties, **Properties Added Recently** (in the last few days), agents or agencies. For properties you can limit it to **Only These Statuses**, **Types** or **Locations**, or **Featured Properties Only**.
    - the **number of terms**, for example how many locations, property types or features your website has.
- **Hide Counts Of Zero** and **Thousands Separator**.
- **Layout**: **Design Variation**, **Label Position** (Below, Above or Beside the number), **Line Above** and **Dividers Between Counts**.
- **Animation**: **Count Up**, **Duration** and **Delay Between Counts**.

---

## RH: Marquee

A line of property types, locations or other terms that scrolls across the screen without stopping.

![RH: Marquee](images/elementor-widgets-dark/marquee.jpg)

- **Taxonomies**: Choose what to show, for example Property Type and Location.
- **Maximum Terms**, **Order By**, **Hide Terms Without Properties**, **Link To Archive** and **Show Property Count**.
- **Separator**: The symbol between the terms. (Default: ✦)
- **Motion**: **Cycle Duration**, **Direction** (Left or Right) and **Pause On Hover**.

---

## RH: Favourite Properties Button

A heart button for the header. It links to the favourites page and shows the number of saved properties in a small badge.

![RH: Favourite Properties Button](images/elementor-widgets-dark/fav-button.jpg)

- **Link**: Leave it empty to link to the **Favorites** section of the Dashboard page, or add your own link.
- **Accessibility Label**: The button name for screen readers. (Default: Saved properties)
- **Display Count Badge** and **Hide Badge When Empty**.
