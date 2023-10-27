This Security Statement is aimed at providing you with information about the measures put in place to ensure your data is handled securely by the Risk Matrix. Risk data is highly sensitive information, and we are committed to protecting your data from any unwanted or unauthorized access.

### 1. Certified by Microsoft _(Pending)_
Risk Matrix by Profitbase is certified by Microsoft. This means that the visual is tested by Microsoft to verify 
that it doesn't access external services or resources, and that it follow secure coding patterns and guidelines.

### 2. Hosting model and data  
The image below describes how the Visual is hosted and isolated in Power BI, and how data is ingested and managed by the Visual.
Risk Matrix by Profitbase is a Power BI custom visual. Each custom visual run in an isolate sandbox within a Power BI report page, called an iFrame. All data available to the visual is pushed from the Power BI model and query engine TO the visual. The visual does not fetch any data on its own.  

![Risk Matrix Security](https://github.com/Profitbase/PowerBI-visuals-Risk/assets/82056309/712209ef-f68e-41cd-b43f-3009a844b9ec)



### 3. Hosting model and isolation  
The Visual does not in any way access data or any other type of information outside of the Visual itself, including its hosting environment.  