## Installation & setup

### How do I install the visual?
The visual is available exclusively from Microsoft AppSource, directly in Power BI Desktop or the Power BI service:

1. In the visualizations pane, click the three dots followed by **Get more visuals**.
2. Search for **"Risk Matrix by Profitbase"** and click the visual.
3. Click **Add** – it will now be available in the visualizations pane.

See [Getting the visual](https://github.com/Profitbase/PowerBI-visuals-Risk/wiki/Getting-the-visual) for a step-by-step walkthrough with screenshots.


### I added the visual but it's blank. What's wrong?
The visual needs data in all three mandatory field buckets before it renders:

* **Category data** – the field containing your individual risks
* **Axis X** – a *numeric* field for Probability or Impact
* **Axis Y** – a *numeric* field for the other one (Impact or Probability)

The most common cause of a blank visual is a missing axis field, or an axis field that is formatted as text instead of a number. Check the data type in the Power BI data model.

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
Its value is outside the configured axis range. Check that **Axis Min/Max** cover the full range of your data. For example, if your data contains an impact of 12 but Axis Max is 10, that risk won't be placed where you expect.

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
