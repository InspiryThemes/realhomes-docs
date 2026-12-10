# Single Property Widgets (Dark)

!!! info "Important"

    These widgets are introduced in RealHomes Elementor Addon {== **v3.1.0** ==} (RealHomes **v5.1.0**). They build the single property page of the [Dark demos](dark-demos-setup.md).

These widgets show the parts of a property page: the hero gallery, overview, features, floor plans, the agent and more. Add them to an Elementor **Single Property** template. Each widget reads the data of the property being viewed, so you set them up once for all properties.

You will find them in the Elementor panel under the **RealHomes Ultra Single Property** category. Type the widget name in the Elementor search box to find it quickly.

| Widget | What It Shows |
| --- | --- |
| [RH: Single Property Gallery V5 (Immersive)](#rh-single-property-gallery-v5-immersive) | A full-screen photo slideshow with the title, price and key facts |
| [RH: Single Property Meta V4](#rh-single-property-meta-v4) | The overview tiles: bedrooms, bathrooms, area and more |
| [RH: Single Property Features V3](#rh-single-property-features-v3) | The property features |
| [RH: Single Property Additional Details V3](#rh-single-property-additional-details-v3) | The additional details as label and value rows |
| [RH: Single Property Floor Plans V5](#rh-single-property-floor-plans-v5) | Floor plans in tabs, with their sizes |
| [RH: Single Property Attachments V3](#rh-single-property-attachments-v3) | The attached files, to view or download |
| [RH: Single Property Energy Performance V2](#rh-single-property-energy-performance-v2) | The energy class scale and EPC meter |
| [RH: Single Property Mortgage Calculator V3](#rh-single-property-mortgage-calculator-v3) | A mortgage calculator with a monthly total |
| [RH: Single Property Schedule A Tour V3](#rh-single-property-schedule-a-tour-v3) | A tour booking form with days and time slots |
| [RH: Single Property Nearby Places V2](#rh-single-property-nearby-places-v2) | Nearby places from Yelp, with travel times |
| [RH: Single Property Walk Score V2](#rh-single-property-walk-score-v2) | Walk, transit and bike scores |
| [RH: Single Property Analytics V2](#rh-single-property-analytics-v2) | A chart of the property views |
| [RH: Single Property Agent V3](#rh-single-property-agent-v3) | The property agents with a contact form |
| [RH: Comments V3](#rh-comments-v3) | Comments and reviews with star ratings |
| [RH: Single Property RVR Price Details V2](#rh-single-property-rvr-price-details-v2) | Vacation rental fees, bulk prices and seasonal prices |
| [RH: Single Property RVR Guests Accommodation V2](#rh-single-property-rvr-guests-accommodation-v2) | The rooms, beds and guests of a vacation rental |
| [RH: Single Property RVR Amenities V1](#rh-single-property-rvr-amenities-v1) | The amenities of a vacation rental |

---

## Before You Start

- Create the template in **Templates ➤ Theme Builder** (Elementor Pro) or with the RealHomes single property template option. See [Single Property (Ultra)](single-property-elementor-ultra.md) for the steps.
- While you edit the template, choose a property in **Preview Settings**, so the widgets show real data.

!!! tip "Show In Editor When Empty"
    Many widgets hide themselves on the website when a property has no data for them, for example no floor plans. The option **Show In Editor When Empty** (or **Sample Data In Editor**) keeps them visible in the Elementor editor with sample content, so you can still design them.

!!! tip "Animations and accessibility"
    Animations are skipped for visitors who turned on **reduced motion** in their device settings. Every widget works on tablets, phones and RTL websites, and lays itself out from its own width, so it fits a wide content column or a narrow sidebar.

---

## RH: Single Property Gallery V5 (Immersive)

The hero of the property page. The property photos play as a full-screen slideshow with a slow pan effect, and the title, price, key facts and a button sit on top.

![RH: Single Property Gallery V5](images/elementor-widgets-dark/sp-gallery-v5.jpg)

- **Gallery**: **Maximum Photos** (0 shows all), **Photo Caption** and **Open Photo In Lightbox On Click**.
- **Slideshow**: **Autoplay** with **Time Per Photo**, **Pause While Reading** (stops while the mouse is over the text), **Slow Pan Effect** and **Swipe To Change Photo**.
- **Top Bar**: **Breadcrumbs** and the **Favourite**, **Share** and **Print** buttons.
- **Property Info**: **Status**, **Type**, **Featured** and **Custom Label** tags, the **Address** and the **Key Facts**.
- **Price & Button**: **Price** (with **Old Price**), the **Line Below Price** (price per area unit or your own text) and a **Button** (Default: Schedule a Viewing).
- **Slideshow Controls**: **Progress Segments**, **Photo Counter**, **Play / Pause**, **Previous / Next** and an **All Photos** button.
- **Layout**: **Height**, **Content Width** and spacing. **Room For Overlapping Section** leaves space at the bottom when the next section is pulled up over the hero.

---

## RH: Single Property Meta V4

The **Overview** of the property as tiles: bedrooms, bathrooms, garages, area, year built and more.

![RH: Single Property Meta V4](images/elementor-widgets-dark/sp-meta-v4.jpg)

- **Heading**: **Title** (Default: Overview) and the **Property ID**.
- **Meta Items**: Choose the items and their order. **Append Additional Fields** adds your custom fields. **Unit Beside Value** shows the unit next to the number. **Link Type / Status / City** links these to their archive pages.
- **Layout**: **Columns**, **Minimum Tile Width**, **Text Order**, **Lift On Hover** and **Reveal Tiles On Scroll**.

---

## RH: Single Property Features V3

The property features as pills, cards or a plain list.

![RH: Single Property Features V3](images/elementor-widgets-dark/sp-features-v3.jpg)

- **Link To Feature Archive**: **As Set In Customizer**, **Yes** or **No**.
- **Order** (A to Z or Z to A) and **Maximum Features** (0 shows all).
- **Group By Parent Feature**: Shows child features under their parent feature. See [Group Property Features](property-settings.md#group-property-features).
- **Collapse Long Lists**: Shows some features with a **Show all** button for the rest.
- **Item Style**: **Outlined Pill**, **Filled Card** or **Plain List**.

---

## RH: Single Property Additional Details V3

The additional details of the property, as label and value rows.

![RH: Single Property Additional Details V3](images/elementor-widgets-dark/sp-additional-details-v3.jpg)

- **Append Additional Fields**: Also show the fields made with the **New Field Builder**.
- **Maximum Details** and **Collapse Long Lists** (with a **Show all** button).
- **Layout**: **Columns**, **Label Position**, **Label Width**, **Value Alignment** and **Reveal Rows On Scroll**.

---

## RH: Single Property Floor Plans V5

The floor plans, with each plan's price, size, bedrooms and bathrooms.

- **Show Plans As**: **Tabs** or **One After Another**.
- **Plan Description**, **Open Plan In Lightbox** and a **Full Size** button.
- **Specs**: Choose which plan details to show.
- **Layout**: **Specs Position**, **Plan Width**, **Tabs That Don't Fit** (wrap or scroll sideways) and **Drafting Grid Behind Plan**.

---

## RH: Single Property Attachments V3

The files attached to the property, such as brochures and PDFs.

- **File Name**: **Media Caption** or **File Name**. **File Type** and **File Size** can show beside it.
- **Clicking A File**: **Downloads It** or **Opens It In A New Tab**. **Open Images In Lightbox** shows image files in a lightbox.
- **Order** and **Maximum Files**.

---

## RH: Single Property Energy Performance V2

The property's energy class on a coloured scale, the energy figures, and an EPC meter.

![RH: Single Property Energy Performance V2](images/elementor-widgets-dark/sp-energy-v2.jpg)

- **Certificate Link**: A link to the EPC certificate file.
- **Energy Class Scale**: The A to G scale with a flag on the property's class (Default flag: This home).
- **Stats**: Tiles with the energy figures. **More Stats From Additional Fields** adds your own fields.
- **EPC Meter**: Current and **Potential Rating** pins on a meter.

---

## RH: Single Property Mortgage Calculator V3

A mortgage calculator that starts with the property price. Visitors change the term, down payment and interest rate, and see the monthly payment.

![RH: Single Property Mortgage Calculator V3](images/elementor-widgets-dark/sp-mortgage-v3.jpg)

- **Follow Status Setting**: Show the calculator only for the property statuses chosen in **Easy Real Estate ➤ Mortgage Calculator**. With none chosen, it shows for every property. (Default: Yes)
- **Starting Values**: **Loan Terms**, **Selected Term**, **Down Payment**, **Interest Rate**, and a **Home Price** for properties without a price. You can also set the slider limits.
- **Fields**: **Property Tax** (per month or year) and a **Fee** field (Default label: Maintenance).
- **Result**: The monthly total, **Loan Totals** (loan amount and total interest) and a **Disclaimer**.

---

## RH: Single Property Schedule A Tour V3

A tour booking form. Visitors choose **in person** or **video chat**, a day and a time, then send their details to the property agent.

![RH: Single Property Schedule A Tour V3](images/elementor-widgets-dark/sp-schedule-tour-v3.jpg)

- **Tour Type**: Show the In Person / Video Chat choice.
- **Days**: **Days To Offer** (Default: 21), **Start From Today** and **Closed Days** (Default: Monday).
- **Time Slots**: Add your time slots. **Mark Booked Slots** shows taken times.
- **Contact Card**: A **Summary** of the chosen tour, the **Agent Photo**, and the form fields (**Phone** and **Message** can be hidden).

---

## RH: Single Property Nearby Places V2

Places near the property from **Yelp**, such as schools, restaurants and shops, with ratings and walking or driving times.

!!! note
    Places come from Yelp. Add your **Yelp Fusion API key** in **Customizer ➤ Property Detail Page ➤ Yelp Nearby Places**. The property needs a location on the map.

- **Categories**: **As Set In Customizer**, or **Choose Here** your own categories.
- **Places Per Category**, **Order Places By** (Distance, Best Match, Rating, Number Of Reviews) and **Search Radius**.
- **Distance & Travel Time**: **Distance Unit**, and walking or driving time from the **Walking Speed** and **Driving Speed**.
- **Show Categories As**: **Tabs** or **One After Another**.

---

## RH: Single Property Walk Score V2

The property's **Walk Score**, **Transit Score** and **Bike Score** as rings, with a short description.

![RH: Single Property Walk Score V2](images/elementor-widgets-dark/sp-walk-score-v2.jpg)

!!! note
    Scores come from Walk Score. Add your **Walk Score API key** in **Customizer ➤ Property Detail Page ➤ Walk Score**. The property needs a location on the map.

- **Full Report Link** and **Walk Score Logo**.
- **Keep Scores For**: How long the scores are saved before they are asked again. (Default: 24 hours)
- **Scores**: **Description** and **Short Note**.
- **Layout**: **Columns**, **Ring Position** and **Fill Rings On Scroll**.

---

## RH: Single Property Analytics V2

A bar chart of the property views, by month or by day.

!!! note
    Views come from Property Analytics. Turn it on in **RealHomes ➤ Settings ➤ Dashboard ➤ Property Analytics**. See [Property Analytics](dashboard-property-analytics.md).

- **Total Views**: For **The Chart's Period** or **All Time**.
- **Bars Show**: **Months** (Default: 12) or **Days** (Default: 14).
- **Count**: **Every View** or **Unique Visitors (by IP)**.
- **Table View Button**: Shows the numbers as a table, which is also good for screen readers.

---

## RH: Single Property Agent V3

The property's agents, each with a card and a contact form. If a property has more than one agent, visitors switch between them with tabs.

![RH: Single Property Agent V3](images/elementor-widgets-dark/sp-agent-v3.jpg)

- **Layout Style**: **Auto** follows the widget's width: in a sidebar the card sits above the form, and in the content area the card sits beside the form.
- **Heading**, **Agent Count** and **Most Agents Shown** (Default: 4).
- **Agent Card**: **Label Above Name** (the agency, or your own text), **Rating**, **Short Bio**, **Social Links** and a **Listings Link** with the count.
- **Contact Form**: **Phone Required** and the form texts.
- **Message Topics**: Chips such as "Book a viewing" that visitors press to fill the message.

---

## RH: Comments V3

Comments with **star ratings** and a rating summary. It works on property pages and blog posts.

![RH: Comments V3](images/elementor-widgets-dark/sp-comments-v3.jpg)

- **Replace Theme Comments**: Use this widget instead of the theme's comments. (Default: Yes)
- **Star Ratings**: **Follow Theme Settings**, **Always** or **Never**. **Rating Required** makes a rating needed to post.
- **Rating Summary** and **Rating Breakdown**: The average rating and a bar for each star.
- **Comment List**: **Avatar** (photo, initials or none), **Date Format**, and badges for the **Post Author** and the **Property Agent**.
- **Comment Form**: The form, with an optional **Website** field.

---

## RH: Single Property RVR Price Details V2

For **vacation rentals**. Shows the extra fees, **bulk prices** (for longer stays) and **seasonal prices** of the property.

![RH: Single Property RVR Price Details V2](images/elementor-widgets-dark/sp-rvr-price-details-v2.jpg)

- **Note**: Shown beside the title. `{price}` becomes the property price.
- **Fees & Charges**: The fees added in the property's **Fees & Amenities** tab, and how each fee is charged (for example "per night, per guest").
- **Bulk Prices**: With a **Savings Badge** (how much cheaper than the regular price) and **Highlight Best Deal**.
- **Seasonal Prices**: **Hide Past Seasons**, and **Mark Current / Next Season** with a tag.

---

## RH: Single Property RVR Guests Accommodation V2

For **vacation rentals**. Shows each room as a card with its beds and the number of guests.

![RH: Single Property RVR Guests Accommodation V2](images/elementor-widgets-dark/sp-rvr-guests-v2.jpg)

- **Note**: `{guests}`, `{beds}` and `{rooms}` become the totals, for example "9 guests · 6 beds".
- **Total Guests From**: **Sum Of The Rooms** or the **Property's Guests Capacity** (set in the property's Vacation Rentals tab).
- **Room Cards**: Show **Beds** and **Guests**.

---

## RH: Single Property RVR Amenities V1

For **vacation rentals**. Shows the amenities of the property, with a **Show all** button for long lists.

![RH: Single Property RVR Amenities V1](images/elementor-widgets-dark/sp-rvr-amenities-v1.jpg)

- **Amenities From**: **Property Features**, **Vacation Rentals: Included** or **Vacation Rentals: Outdoor Features**.
- **Order**: As Entered, A to Z or Z to A.
- **Amenities Shown At First**: The rest appear with the button. (Default: 12)
