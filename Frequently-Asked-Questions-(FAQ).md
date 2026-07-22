## Installation & setup

### How do I install the visual?
The visual is available exclusively from Microsoft AppSource, directly in Power BI Desktop or the Power BI service:

1. In the visualizations pane, click the three dots followed by **Get more visuals**.
2. Search for **"Risk Matrix by Profitbase"** and click the visual.
3. Click **Add** – it will now be available in the visualizations pane.

See [Getting the visual](https://github.com/Profitbase/PowerBI-visuals-Risk/wiki/Getting-the-visual) for a step-by-step walkthrough with screenshots.

### Can I download the visual from GitHub or profitbase.com?
No. AppSource is the only distribution channel for this visual. Getting it from AppSource also means you always receive updates automatically and run the Microsoft-certified version.

### The visual is blank after I added it. What's wrong?
It needs data before it renders. See [The visual is blank or shows nothing](#the-visual-is-blank-or-shows-nothing) in the Troubleshooting section.

---

## Data & configuration

### What data do I need?
At minimum, one row per risk with:

* A label identifying the risk (e.g. risk name or ID)
* A Probability value (numeric)
* An Impact value (numeric)

Optionally, a numeric measure (e.g. Financial Impact) for bubble sizing.

### Which axis is Probability and which is Impact?
That is entirely up to you. Axis X and Axis Y are interchangeable – put Probability on one and Impact on the other. Just make sure the two buckets don't hold the same field.

### Why do the axis fields have to be numeric?
The visual plots risks by value along a continuous scale divided into categories. Text values (like "High"/"Medium"/"Low") can't be placed on a numeric axis. If your source data uses text, map it to numbers in your model first (e.g. Low = 1, Medium = 2, High = 3).

### How do I change the number of rows and columns?
In the Format pane, under **Axis options**, set **Categories**:

* Categories on Axis X = number of columns
* Categories on Axis Y = number of rows

You can configure X and Y independently, so a 5×3 or 3×5 matrix works just as well as the classic 5×5.

### My probability scale goes from 1 to 10 – how do I set up the axis?
Set **Axis Min** to 0 and **Axis Max** to 10, then choose the number of categories. With 5 categories, values 1–2 land in the first column, 3–4 in the second, and so on up to 9–10 in the fifth. The visual distributes values evenly across the range you define.

### A risk falls outside the matrix. Why?
Its value is outside the configured axis range. See [A risk is missing or falls outside the matrix](#a-risk-is-missing-or-falls-outside-the-matrix) in the Troubleshooting section.

### What does the Size bucket do?
It's optional. Without it, all bubbles are the same size. When you add a numeric field (for example "Financial Impact"), the bubble size reflects the total value of that measure within each bubble – letting you show a third dimension of your risks.

See [Adding data to the visual](https://github.com/Profitbase/PowerBI-visuals-Risk/wiki/Adding-data-to-the-visual).

### Does the visual interact with other visuals on the page?
Yes. The Risk Matrix cross-filters and cross-highlights like a native Power BI visual, which makes it a great starting point for analyzing risks – click a bubble or sector and the rest of the report page responds.

---

## Formatting

### How do I change the colors of the sectors?
1. Click the ellipsis (…) in the top right corner of the visual to enter edit mode.
2. Click the sector you want to change – the color cycles to the next color in the list defined in the Format pane under **Colors**.
3. Click **Back to report** when you're happy.

By default the first three colors are used. Add more colors in the Format pane if you want additional options to cycle through.

See [Colors](https://github.com/Profitbase/PowerBI-visuals-Risk/wiki/Colors) for a step-by-step walkthrough.

### Can I use a different color for every single sector?
Yes. Add as many colors as you need to the color list in the Format pane, then click each sector in edit mode until it shows the color you want.

### How do I change the bubble sizes?
Bubble sizes are driven by the measure in the **Size** bucket, not by a formatting slider. To resize bubbles, change or remove the sizing field. With no field in Size, all bubbles are equal.

---

## Troubleshooting

Solutions for the most common issues. If none of these solve your problem, submit an issue on [GitHub Issues](https://github.com/Profitbase/PowerBI-visuals-Risk/issues).

### The visual is blank or shows nothing
**Cause:** The visual needs data in all three mandatory field buckets before it renders:

* **Category data** – the field containing your individual risks
* **Axis X** – a *numeric* field for Probability or Impact
* **Axis Y** – a *numeric* field for the other one (Impact or Probability)

**Solution:** Make sure all three buckets are populated. The most common cause of a blank visual is a missing axis field, or an axis field formatted as text instead of a number – check the data type in the Power BI data model.

### I can't find the visual in AppSource
**Cause:** Your organization's Power BI administrator may have restricted custom visuals, or blocked AppSource downloads for your tenant.

**Solution:** Search for the exact name "Risk Matrix by Profitbase". If it still doesn't appear, contact your Power BI administrator and ask them to allow the visual (for example via the organizational visuals store).

### A risk is missing or falls outside the matrix
**Cause:** The risk's value is outside the configured axis range. For example, if your data contains an impact of 12 but **Axis Max** is 10, the risk won't be placed where you expect.

**Solution:** Check that **Axis Min** and **Axis Max** cover the full range of your data on both axes. See [Axis options](https://github.com/Profitbase/PowerBI-visuals-Risk/wiki/Axis-options).

### The axis won't accept my Probability/Impact field
**Cause:** Axis fields must be numeric. Text values like "High", "Medium" or "Low" can't be placed on a numeric axis.

**Solution:** Change the data type of the field to a number in the data model, or map your text values to numbers (e.g. Low = 1, Medium = 2, High = 3).

### All bubbles are the same size
**Cause:** This is expected when the **Size** bucket is empty.

**Solution:** Add a numeric field (for example "Financial Impact") to the **Size** bucket. Bubble size then reflects the total value of that measure within each bubble. See [Adding data to the visual](https://github.com/Profitbase/PowerBI-visuals-Risk/wiki/Adding-data-to-the-visual).

### Clicking a sector doesn't change its color
**Cause:** Sector colors can only be changed in edit mode, and each click cycles to the *next* color in the color list.

**Solution:** Click the ellipsis (…) in the top right corner of the visual to enter edit mode, then click the sector repeatedly until you reach the color you want. If the color you need never appears, add it to the color list in the Format pane under **Colors** first. See [Colors](https://github.com/Profitbase/PowerBI-visuals-Risk/wiki/Colors).

### My license key isn't accepted
**Cause:** The key may be incomplete, entered in the wrong place, or not assigned to your user.

**Solution:**

1. Select the visual and open the Format pane – the license key goes in the dedicated license field.
2. Make sure you paste the complete key, with no extra spaces.
3. Verify in the Microsoft 365 admin center that a license is assigned to your user.

If it still doesn't work, contact us at **pbi.visuals@profitbase.com**.

### The visual stopped working after a Power BI update
**Solution:** The AppSource version updates automatically, so make sure you're running the latest version. If the problem persists, report it on [GitHub Issues](https://github.com/Profitbase/PowerBI-visuals-Risk/issues) with screenshots and steps to reproduce.

---

## Licensing & premium features

### Is the visual free?
The core visual is free to use. Additional premium features require a license, which can be purchased through Microsoft AppSource.

### How do I activate my license?
1. Select the visual in your report.
2. Open the Format pane.
3. Paste your license key into the license field.

### How do we assign licenses to users in our organization?
Licenses are assigned through the Microsoft 365 admin center. See Microsoft's guide: [How do we assign the licenses?](https://learn.microsoft.com/en-us/power-bi/developer/visuals/licensing-faq#how-do-we-assign-the-licenses-)

### We're a larger organization – can we get an Enterprise license?
Yes. Contact Profitbase at **pbi.visuals@profitbase.com** to discuss an Enterprise license.

See [Using premium features](https://github.com/Profitbase/PowerBI-visuals-Risk/wiki/Using-Premium-Features).

---

## Security & privacy

### Does the visual send my risk data anywhere?
No. The visual runs in an isolated sandbox (iFrame) inside the Power BI report page. All data is pushed **to** the visual by the Power BI model and query engine – the visual never fetches data on its own and does not access anything outside itself, including its hosting environment.

### Is the visual certified by Microsoft?
Yes. Risk Matrix by Profitbase is certified by Microsoft. This means Microsoft has tested the visual to verify that it doesn't access external services or resources and that it follows secure coding patterns and guidelines.

See the full [Security statement](https://github.com/Profitbase/PowerBI-visuals-Risk/wiki/Security).

---

## Getting help

### I found a bug – what do I do?
Submit an issue on [GitHub Issues](https://github.com/Profitbase/PowerBI-visuals-Risk/issues), and we'll answer as quickly as we can. Include screenshots and steps to reproduce if possible.

### I have a feature request or a general question.
Post it in [GitHub Discussions](https://github.com/Profitbase/PowerBI-visuals-Risk/discussions) and we'll follow up there.

### Is there a video tutorial?
Yes – watch the [intro to Risk Matrix by Profitbase](https://www.youtube.com/watch?v=KMG6hRW0lpQ) on YouTube.
