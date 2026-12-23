# Property Importer

!!! info "Important"

    The **RealHomes Property Importer** plugin is introduced in RealHomes {== **v5.2.0** ==}. It needs the RealHomes theme, or a RealHomes child theme, and Easy Real Estate **v3.2.0** or later.

The **RealHomes Property Importer** brings your listings into RealHomes from a file or a feed, so you don't have to add them one by one. It can:

- import properties from a **CSV**, **Excel**, **XML** or **JSON** file, or a **Google Sheet**
- read **Kyero**, **REAXML**, **Property Finder** and **Rightmove BLM** listings with no setup
- download the photos into your Media Library
- **update the same properties** when you run the import again, instead of adding copies
- **sync automatically** with a feed link or a Google Sheet
- **undo** an import

---

## Install the Plugin

1. Make sure **RealHomes** and **Easy Real Estate** are active and up to date.
2. Go to **Dashboard ➤ RealHomes ➤ Plugins**.
3. Find **RealHomes Property Importer**, click **Install Now**, then **Activate Now**.
4. Open the importer:

!!! success "Import Properties"
    <span class="nav-step">Dashboard</span> ➤ <span class="nav-step">Easy Real Estate</span> ➤ <span class="nav-step">Import Properties</span>

![Import Properties page](images/property-importer/import-list.png)

Only administrators can import properties.

---

## Supported Files and Feeds

| Source | Upload a file | Link with automatic sync |
| --- | --- | --- |
| CSV | Yes | Yes |
| Excel (`.xlsx`) | Yes | Yes |
| Google Sheets | | Yes |
| XML or JSON from any software | Yes | Yes |
| Kyero (XML) | Yes | Yes |
| REAXML (XML) | Yes | Yes |
| Property Finder (XML) | Yes | Yes |
| Rightmove BLM (`.blm`, or a `.zip` with its photos) | Yes | Yes |

Files can be up to **50 MB**, and each import reads up to **20,000 properties**. Old Excel files (`.xls`) are not supported. Save them as `.xlsx` or CSV first.

---

## Prepare Your Spreadsheet

If you import a feed from another software, skip this section.

On the **Import Properties** page, click **Download a sample file** to get a CSV file with example listings. Replace them with your own.

- The **first row** holds the column names. Each row below it is one property.
- Give every property a **Reference** that never changes, such as `RH-2001`. The importer uses it to recognise the property later.
- In Excel, use the **first sheet** of the file.

| Column | What to write |
| --- | --- |
| **Reference** | Your own ID for the property. It is also saved as the Property ID |
| **Title**, **Description** | The text of the property. Without a title, the importer makes one, such as *3 Bedroom Villa in Miami* |
| **Status**, **Type**, **City** | For example *For Sale*, *Villa*, *Miami*. New ones are created for you |
| **Price** | `1250000`, `$1,250,000` and `1.250.000 €` all work |
| **Price Postfix** | Text after the price, such as *Monthly* |
| **Bedrooms**, **Bathrooms**, **Garages**, **Area**, **Lot Size**, **Year Built** | Numbers |
| **Area Unit** | For example *Sq Ft* or *m²* |
| **Features** | Separate them with commas, for example *Swimming Pool, Garden* |
| **Address**, **Latitude**, **Longitude** | Latitude and longitude place the property on the map |
| **Images** | Links to the photos, separated by `|`. The first one becomes the featured image |
| **Featured** | *yes* or *no* |
| **Agent** | Name or email of an agent who is already on your website |

You can leave out any column you don't need. Your columns can also have other names, because you match them in step 2.

---

## Import Properties

### **Step 1: Choose the Source**

1. Go to **Dashboard ➤ Easy Real Estate ➤ Import Properties** and click **New Import**.
2. Enter an **Import Name**, for example *Office listings*.
3. Choose the **Source**:
    - **Upload a file** – choose a file from your computer.
    - **Link to a file or Google Sheet** – paste the link of your feed or sheet. Choose this if you want automatic sync.
4. Click **Continue**.

![Choose the source of the import](images/property-importer/choose-source.png)

!!! tip "Using a Google Sheet"
    In Google Sheets, click **Share**, set the access to **Anyone with the link**, then paste the link into the importer. If the sheet has more than one tab, open the tab with your listings before you copy the link from the address bar.

### **Step 2: Match the Columns**

The importer shows every column of your file with example values. Columns it recognises are matched already, including common Spanish, French, German, Italian and Portuguese names.

![Match the columns of your file](images/property-importer/match-columns.png)

1. Check the field under **Import into** for each column.
2. Choose a field for any column that is not matched, or leave it on **Do not import**.
3. To keep a column that has no matching field, choose **Additional detail**. It is added to the property's additional details under its column name.

You need at least a **Title**, **Type**, **Location** or **Property ID** column.

### **Step 3: Set the Import Options**

The options are below the columns.

![Import options](images/property-importer/import-options.png)

#### **Unique ID Column**
The column that never changes for a listing, such as its reference. The importer uses it to find the same property on later runs. For Kyero, REAXML, Property Finder and Rightmove BLM, it is chosen for you.

With **None, match by title and address**, a property is added again if its title or address changes.

Each ID can be used only once in a file. If two rows have the same ID, the first one is imported and the importer tells you which row was left out.

#### **Status of New Properties**
**Published**, **Draft** or **Pending review**. Choose **Draft** if you want to check the properties before they go live. (Default: Published)

#### **Existing Properties**
Updates the properties from earlier runs when their data changes in the file. Turn it off to only add new properties. (Default: On)

#### **Listings No Longer in the File**
What happens to a property when its listing leaves the file or feed, for example because it was sold. (Default: Keep them)

- **Keep them** – the property stays as it is.
- **Unpublish them** – the property becomes a draft.
- **Move them to the trash** – the property goes to the trash.

Only properties added by this import are touched. If a listing returns to the file, its property comes back with the status it had before.

#### **Images per Property**
The most photos to import for each property, from 1 to 100. (Default: 20)

#### **Automatic Sync**
Shown for links only. See [Automatic Sync](#automatic-sync). (Default: Off)

### **Step 4: Run the Import**

1. Click **Save and Import**. To set up the import now and run it later, click **Save Only**.
2. Wait for **Import finished**. Imports with many photos take longer.
3. Click **View Imported Properties** to check the result.

![A finished import](images/property-importer/import-finished.png)

You can close the page while the import runs. It continues in the background. To end it early, click **Stop**. The import stops after the property it is working on, and the properties already imported stay.

If something could not be imported, such as a photo with a broken link, the importer shows the row and the reason. The property itself is still added when only a photo fails.

!!! tip "Start small"
    For your first import, use a file with two or three properties. Check them on your website, then import the full file.

---

## Update Your Properties

### **With a New File**

1. On the **Import Properties** page, click **Edit** next to the import.
2. Click **Change the source** and choose the new file.
3. Click **Continue**, then **Save and Import**.

Always update the import you already have. A **New Import** of the same file adds the properties again, because each import only knows its own properties.

### **What Changes on Each Run**

- **New listings** are added.
- **Changed listings** are updated.
- **Unchanged listings** are left alone, and their photos are not downloaded again.
- **Photos that failed** are tried again on the next runs, up to five times in total. Until then, the property keeps the photos it had.
- **Properties you moved to the trash** stay there. Restore a property to have it updated again.
- **Properties you deleted permanently** are not added again. To add them again, edit the import and tick the box next to **Deleted Properties**.

The columns of your file can change order, and new ones can be added. The importer finds each column by its name. If the **Unique ID Column** is missing or has a new name, the import stops without changing anything, and you need to match the columns again.

If you edit an imported property in WordPress, your edits stay until that listing changes in the file. Then the values from the file replace them. An empty cell never removes a value from a property, except for the price.

If a listing no longer has a price, for example because it changed to **Price on Application**, its old price is removed from the property. Your website then shows your [Empty Price Text](price-format-settings.md) instead. If the price column is missing or every price in the file is empty at once, all prices stay as they are.

### **Automatic Sync**

Imports from a link can run on their own. Open the import, set **Automatic Sync** to **Every hour**, **Twice a day** or **Once a day**, and save it. The first sync runs a few minutes later.

To check for changes right away, click **Run Now** on the **Import Properties** page.

!!! info "Scheduled tasks"
    Automatic sync uses WordPress scheduled tasks (WP-Cron), which run when someone visits your website. If your website has few visitors, ask your hosting provider to set up a real cron job for WordPress.

---

## Undo or Delete an Import

- **Undo** – open the import and click **Undo This Import**. All its properties move to the trash, where you can restore them. This includes properties from every run of that import. **Automatic Sync** is turned off as well, so they don't come back on their own. If you run the import again, they are restored.
- **Delete** – on the **Import Properties** page, click **Delete**. The import and its sync are removed, but its **properties stay** on your website.

!!! warning "Undo before you delete"
    To remove an import and its properties, click **Undo This Import** first. Once the import is deleted, it can no longer be undone.

The import page also keeps a **History** of the last ten runs, with the result and any problems.

---

## Portal Feeds

The importer recognises these formats on its own, and matches their fields and codes to RealHomes.

### **Kyero**
The XML format used by many agencies in Spain, Portugal and France. Export the Kyero XML file from your software, or paste its feed link.

### **REAXML**
The XML format used by agency software in Australia and New Zealand. Only listings with the status **current** are imported. Sold, leased and withdrawn listings follow your **Listings No Longer in the File** option.

The link or file must hold **all your listings**. A folder that receives one small file for each change is not supported.

### **Property Finder**
The XML feed used by agencies in the UAE and other countries in the Middle East. Codes for the property type and amenities become readable names, such as *Apartment*.

### **Rightmove BLM**
The format UK agency software uses to send listings to Rightmove. Upload the `.blm` file, or a `.zip` file with the `.blm` file and its photos. Photos listed by file name are only imported from a zip, so include them.

Listings that are not marked as published in the file are skipped. Direct uploads from your software by FTP are not supported.

### **Other XML and JSON Feeds**
Any XML or JSON file with a list of properties works. You match its fields in step 2, as you do with a spreadsheet.

---

## Good to Know

- **No alerts are sent.** Imported properties don't trigger [event webhooks](event-webhooks.md) or chat alerts, so a large import doesn't flood your channels.
- **US and Canadian MLS data** (RETS and RESO) is not part of this plugin. Use [MLS On the Fly](mls-on-the-fly-setup.md) or [Optima Express](optima-express.md) instead.

---

## Troubleshooting

!!! error "**I don't see Import Properties in the menu**"
    Check that RealHomes or a RealHomes child theme is active, and that Easy Real Estate is v3.2.0 or later. If something is missing, a notice in the dashboard tells you what. You also need to be an administrator.

!!! error "**The link opens a web page, not a file**"
    Paste the direct link to the CSV, Excel, XML or JSON file, not the page with the download button. For Google Sheets, set the access to **Anyone with the link**.

!!! error "**Image skipped**"
    The photo link is wrong, private or not an image. Open the link in a private browser window. If you can't see the photo there, the importer can't download it either.

!!! error "**The properties were added twice**"
    The file was imported with **New Import** instead of the existing import, or no **Unique ID Column** is set. Undo the second import, then choose a unique ID column in the first one.

!!! error "**The file has more than 20,000 listings**"
    One import reads the first 20,000 listings. Split the file into smaller ones and add an import for each. While a file is too long, no property is unpublished or moved to the trash for being missing from it.

!!! error "**The agent is not set**"
    The importer doesn't create agents. Add the agent first, with the same name or email as in the file.

!!! error "**Excel or zip files can't be read**"
    Your server needs the PHP **Zip** extension. Ask your hosting provider to turn it on, or save the sheet as CSV.
