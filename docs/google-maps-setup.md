# How to get Google Maps API Key for your website

### **Login & Select Maps**

Please go to [**Google API Console**](https://cloud.google.com/maps-platform/#get-started). and login with your google account. Once logged in it will display a popup so pick Maps from it.
![Google Maps Setup](images/google-maps/pick-maps-popup.png)

### **Select a New or Existing Project**

Create a new project or select an existing project then click on **Continue** to enable the **API** and any related services.
![RealHomes Documentation](images/google-maps/create-or-existing.png)

### **Activate Billing for your Account**

On the next step you have to create a billing profile. You can consult the [**Official Guide of Google**](https://developers.google.com/maps/billing/gmp-billing) to learn how you can activate billing for you account.

### **Enable Maps Javascript API & Geocoding API**

After creating the billing profile navigate to the Console and click on **APIs** from the right navigation.
![RealHomes Documentation](images/google-maps/google-maps-apis.png)

On this new page, click on **Maps Javascript API** and **Enable** it. Now go back to the **APIs** page and click on **Geocoding API** and **Enable** it as well. This is also needed to make the **Find Address** field work properly on **Property Edit Page**. 
![RealHomes Documentation](images/google-maps/enable-geocoding-api.gif)

### **Restrict the API Key to your Domain Only**

After activating both **APIs** in the previous step now click on the **Navigation Menu** and select **APIs & Services** and click on **Credentials**.

In this section, you will see the name of your **API Key** (so click on it) and restrict it by adding your site URLs (in 3 formats: yourdomain.com, *.yourdomain.com and *.yourdomain.com/*) as shown in the screencast below.
![RealHomes Documentation](images/google-maps/apis-and-services-http-referrers.gif)

!!! warning "Important"
    If you don't restrict the Google Maps API Key then anyone can use it on his website because the API Key is exposed in the code. So, you must restrict the API Key to your domain only.

Copy the generated **Google Maps API key** from the popup. Click on **Close** button to proceed after you copied the **API Key**. 
![RealHomes Documentation](images/google-maps/api-key.png)

Put this **API Key** in the **Maps** Settings of the **RealHomes** theme. Follow the path based on your version:

=== "v4.5.1 and Later"

    !!! success "RealHomes Settings"
        <span class="nav-step">Dashboard</span> ➤ <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">Maps</span>

    ![RealHomes Documentation](images/ere-tabs/google-maps-settings.png)

=== "v4.5.0 and Earlier"

    !!! info "Legacy Settings"
        <span class="nav-step">Dashboard</span> ➤ <span class="nav-step">Easy Real Estate</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">Maps** (tab)</span> ➤ <span class="nav-step">Google Maps API Key</span>

    ![RealHomes Documentation](images/google-maps/google-maps-ere.png)

---

### **Map ID and Advanced Map Markers**

!!! info "Important"
    Map ID and Advanced Map Markers are introduced in RealHomes {== **v5.0.0** ==}.

Google now uses **Advanced Markers** for the pins on a map. They load faster and look sharper, and Google is replacing the old markers with them. RealHomes uses Advanced Markers by default, and they need a **Map ID**.

!!! success "RealHomes Settings"
    <span class="nav-step">Dashboard</span> ➤ <span class="nav-step">RealHomes</span> ➤ <span class="nav-step">Settings</span> ➤ <span class="nav-step">Maps</span>

![Map ID and Advanced Map Markers settings](images/maps/google-maps-map-id-settings.png)

- **Use Advanced Map Markers**: Turn Advanced Markers on or off. Turn it off only if you want to keep the old Google markers. (Default: On)
- **Google Maps Map ID**: Paste the Map ID you create in the Google Cloud Console. It is required when Advanced Map Markers are on.

#### How to Create a Map ID

1. Open the [Map Management](https://console.cloud.google.com/google/maps-apis/studio/maps) page in the Google Cloud Console. Use the same project as your API key.
2. Click **Create Map ID**.
3. Enter a **Name**, for example *My RealHomes Website*.
4. Set **Map type** to **JavaScript** and choose **Vector**.
5. Click **Save**.
6. Copy the **Map ID** and paste it into the **Google Maps Map ID** field in RealHomes, then click **Save Changes**.

!!! note "No Map ID yet?"
    If the **Google Maps Map ID** field is empty, your maps still work. RealHomes simply shows the classic Google markers until you add a Map ID.

!!! tip "Map styles with a Map ID"
    When a Map ID is used, Google ignores the **Google Maps Styles JSON** option. To change the map colours, style the map in the Google Cloud Console (**Map Styles**) and connect that style to your Map ID. The style then shows on your website without any code.

---

### **Default Location for Maps on Single Property & Property Listing Pages**

In this **Maps** settings tab, you can also provide the default location for *New Property Map* and *Properties Listing Map* (when there is no property to display).

!!! info "Legacy Versions (Older than 3.9.0)"
    If you're using RealHomes version **older than 3.9.0**, you can find the related map settings by navigating to:  
    **Dashboard → RealHomes → Customize Settings → Map**

**Verify Domain with Google**: [https://support.google.com/webmasters/answer/35179](https://support.google.com/webmasters/answer/35179)

### **How to Change Google Map Type**

The Google Map Type can be changed in **Dashboard → RealHomes → Customize Settings → Properties Templates & Archives → Google Map Type**.

![RealHomes Documentation](images/google-maps/change-google-map-type.png)