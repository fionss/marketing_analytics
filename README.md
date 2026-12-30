<h2>Bank Marketing Campaign Analysis</h2>
<h4>A Data Analytics Case Study | SQL &bull; Power BI</h4>

<h3>Background and Overview</h3>
<p>Between May 2008 and November 2010, a Portuguese banking institution conducted a series of direct marketing campaigns (phone calls) to exisiting customers. The goal of the campaign was to sell term deposit subscriptions, basically a fixed-term savings product where customers can lock in an amount of money for a period of time and receive interest rates in return.</p>
<p>The 2008 financial global crisis, an economically challenging time for a lot of financial institutions were under a lot of pressure to increase and retain deposits.</p>
<p>This project uses the UCI Bank Marketing dataset, it is one of the well studied and researched real world marketing dataset in data analytics, it contains 41,188 client contact records.</p>

<h3>Executive Summary</h3>
<p>During the campaign period 41,188 contacts were made and 4,640 subscribed, showing an overall conversion rate of 11.27%. The analysis revealed that the conversion rates varied across client segments, number of contact and economic conditions ranging from as low as 3% and high as 42% depending on the factors involved. The analysis identified five primary drivers of conversion:</p>
<ul>
  <li>Clients with a prior successful campaign outcome converted at 65.11%, almost 6 times the base conversion rate.</li>
  <li>Call duration was the strongest behavioural predictor, the average convertors call time duration was 9 minutes while non-converters was 3.8 minutes.</li>
  <li>Students and retired clients convertered more than any other job segment. The conversion rate in students is 31.4%, and with the retired is 25.2% </li>
  <li>Conversion rate declined with every additional contact attempt</li>
  <li>Lower euribor interest rate increased conversion. Clients contacted at rates below 1% converted at 26.49% vs 9.69% when rates were above 4%.</li>
</ul>
<p>These findings are clear and actionable and can be used as a resource that can improve recommendations that can make the campaign more successful.</p>

<img width="600" height="150" alt="Screenshot 2026-10-29 181139" src="https://github.com/user-attachments/assets/ef93a319-1a8a-4527-a05e-0ff0e9479fac" />


<h3>Business Problems</h3>
<h4>Industry Challenges in Direct Marketing Campaigns</h4>
<p>Direct marketing campaigns particularly telephone or cellular based outreach is one of the more challengeing marketing methods today. Before any data is analyzed, these type of campaigns face structural problems that can make them ineffective and unsustainable:</p>
<ul>
  <li><b>Intrusiveness and customer resistance</b></li>
  <p>Cold calling is seen as one of the more intrusive forms of marketing, clients may feel interrupted or pressured are likely not to convert but disengage completely. As consumer tolerance drops because of unsolicited calls declines, there isn't much receptivity to for more calls. </p>
  <li><b>Brand Damage</b></li>
  <p>Repeated or poorly timed contact can damage the institution's reputation. A client who is contacted too frequently, at the wrong time or through an unwelcome channel may develop a negative association with the institution. For a financial institution where trust is a big part of the product, this is highly risky.</p>
  <li><b>Regulatory and compliance risks</b></li>
  <p>Financial institutions face intense regulatory oversight when conducting direct marketing. Contact frequency restrictions, legislation, data protection, and opt-out requirements create obligations that may change how campaigns can be run. Campaigns that ignore regulations will not only face conversion failure but potential chance of fines from regulators.</p>
  <li><b>Wasted budget and low ROI</b></li>
  <p>Poor targeting can mean majorty of campaign spend is directed at clients who were never likely to convert. When the contact is high but the conversion rates are low, the cost of acquisition is unsustainable. Every cost made to unresponsive client is more cost with no return.</p>
  <li><b>Data quality and hygeine</b></li>
  <p>The effectiveness of a campaign is heavily affected by the quality of its data. Things like missing values, outdated contact details, incomplete records all affect accuracy in targeting. Campaigns built on poor data produce poor results regardless of the outreach strategy.</p>
  <li><b>Agent rejection and morale</b></li>
  <p>A high volume of rejection can have a direct human cost. Call center agents are dealing with things like constant non-conversions, hostile responses, stress and disengagement. This leads to high turnover rates.</p>
  <li><b>High agent turnover and operational costs</b></li>
  <p>The combination of rejection, pressure to perform, repetitive work makes direct marketing role one of the highest turnover positions. Every agent that leaves represents training investment, recruitment costs and a productivity gap.</p>
  <li><b>Brand damage</b></li>
  <p>There's an erosion of brand trust when clients feel over-contacted and misunderstood the trust diminishes. In banking where long term client relationships are the foundation of revenue, the pressure of short term campaigns can damage trust and that isn't a good trade-off.</p>
</ul>

<img width="353" height="154" alt="Screenshot 2026-11-02 173558" src="https://github.com/user-attachments/assets/44068f04-6398-46b2-a5e0-e8be495e7ab4" />

<h4>Analytical Problems This Project Adresses</h4>
<p>There are challenges associated with campaigns like this, not using data effectively to guide who is contacted, when, how often, and through which channel. This analysis adresses the gap and frames it around four business questions.</p>

<ol>
  <li>When should campaigns run?</li>
  <li>Who should be targeted first?</li>
  <li>How should clients be targeted?</li>
  <li>What role does the economy play?</li>
</ol>

<h3>Methodology</h3>

<h5>Data Preparation and Modelling</h5>
<ul>
  <li>Data ingestion - The raw dataset was loaded into SQL Server into a raw schema in marketing_analytics database. Column data types were verified and corrected.</li>
  <li>Data cleaning - A clean table raw.bank_marketing_clean was created from the raw table.</li>
  <li>Analysis - Nine SQL queries were written: Overall conversion rate, conversion rate by month, conversion rate by contact channel, previous campaign outcome impact, number of contacts vs conversion rate, conversion rate by job type,  conversion rate by educational level, conversion rate by age group, converter vs on-Converter Profile
.</li>  
</ul>

<h3>Key Insights and Results</h3>
<ul>
  <li><b>Insight 1</b>-11.27% Overall conversion rate.</li>
  <li><b>Insight 2</b>-Strong seasonal patterns in conversion.</li>
  <li><b>Insight 3</b>-Cellular outperforms telephone.</li>
  <li><b>Insight 4</b>-Previous campaign success is a strong indicator of conversion.</li>
  <li><b>Insight 5</b>-Diminishing returns set in quickly.</li>
  <li><b>Insight 6</b>-Retired and student are the highest value.</li>
</ul>

<img width="458" height="156" alt="Screenshot 2026-11-02 173620" src="https://github.com/user-attachments/assets/01648564-7972-436d-9af2-c534640917a9" />

<h3>Dashboard Features</h3>
<p>The Power BI dashboard is structured across three pages to tell an analytical story.</p>

<ol>
  <li><b>Page 1 - Campaign Overview</b></li>
  <ul>
    <li>KPI cards: Total Contacts(41K), total conversions(4,640), conversion rate(11.27%), non-conversion rate(88.73%)</li>
    <li>Line chart: Conversion rate by month. Seasonal performance is visible.</li>
    <li>Donut chart: Overall converted vs non-converted.</li>
    <li>Clustered bar chart: Conversion rate and contact by channel.</li>
  </ul>

  <li><b>Page 2 - Client Segmentation</b></li>
  <ul>
    <li>Clustered bar chart: Conversion rate by job type.</li>
    <li>Clustered bar chart: Conversion rate by education.</li>
    <li>Column chart: Conversion rate by age group.</li>
  </ul>
  
  <li><b>Page 3 - Behavioural Insights</b></li>
  <ul>
    <li>Bar chart: Previous campaign outcome vs conversion rate. The 65% success bar stands out.</li>
    <li>Line chart: Conversion rate across number of contact attempts. </li>
    <li>Comparison table: Converter vs non-converter average profile showing age, cull duration, number of contacts and euribor rates.</li>
  </ul>

  <li><b>Interactive Features</b></li>
  <ul>
    <li>Slicers across all pages: month, contact channel, job, education.</li>
    <li>All visuals respond to slicer selections.</li>
  </ul>
</ol>

<h3>Business Recommendations</h3>
<ol>
  <li>Prioritise engagement with previously converted clients.</li>
  <li>Implement a contact cap of 3-5 calls per client.</li>
  <li>Concentrate campaign volume in March, September, October and December.</li>
  <li>Shift remaining telephone contacts to cellular.</li>
  <li>Reweight targeting towards retired, student and under 25/over 55 segments.</li>
  <li>Account for macroeconomic timing in campaign planning.</li>
  <li>Invest in data hygiene as a company prerequisite.</li>
</ol>

<img width="463" height="236" alt="Screenshot 2026-11-02 172902" src="https://github.com/user-attachments/assets/25380e03-5184-4062-9f3d-439efdd1ead9" />

<h3>Limitations</h3>
<ol>
  <li>The call duration is only known after contact.</li>
  <li>The dataset represents a particular bank and h</li>
  <li></li>
</ol>

<h4>Next Steps</h4>
<p>With more time and resources, the project can be expanded upon</p>
<ul>
  <li>Add euribor rate analysis as an economic context visual, to show how interest rate movements correlate with conversion performance over time.</li>
  <li>Build a client scoring model by using the strongest predictors(previous outcome, job type, age group, contact channel) to rank future contact lists.</li>
</ul>

<h4>Citation:</h4>
  <ul>
    <li>[Moro et al., 2014] S. Moro, P. Cortez and P. Rita. A Data-Driven Approach to Predict the Success of Bank Telemarketing. Decision Support Systems, In press, http://dx.doi.org/10.1016/j.dss.2014.03.001</li>
    <li>Available at: [pdf] http://dx.doi.org/10.1016/j.dss.2014.03.001
                [bib] http://www3.dsi.uminho.pt/pcortez/bib/2014-dss.txt</li>
  </ul>
