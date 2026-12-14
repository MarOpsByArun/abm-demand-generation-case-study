# Rebuilding account targeting to generate new customer business

## Demandbase and HubSpot campaign case study

**Arun Mohan | Marketing Analytics Manager, Market Logic Software**

**Campaign period:** Q1 through the first half of Q2, approximately four and a half months. Campaign year not specified.

**Regions:** EMEA and APAC, aligned with the territories covered by the Sales and BDR teams.

## Results at a glance

| Account progression | Result |
| --- | ---: |
| Engaged accounts meeting the targeting criteria | 20 |
| Accounts progressing to Sales Qualified Lead status | 7 |
| Accounts progressing to opportunities | 3 |
| Closed won deals | 2 |
| Opportunity still under consideration at the reporting point | 1 |
| Combined total contract value of the two won deals | Approximately €500,000 |

The 20 accounts were the qualified fit subset of a larger engaged audience, not the entire campaign audience. The €500,000 figure represents the combined total contract value of two won deals. It is not ARR or recognised revenue. Results and ownership are based on my account of the campaign; this document does not reproduce confidential CRM records.

## The business problem

New customer deals were slowing. Existing client business was also producing fewer deals, putting pressure on the annual Sales target. Our account targeting criteria had not been refreshed, and the existing approach offered little audience specific content.

My reporting highlighted the need to examine additional verticals and change how we selected and engaged prospective accounts. The campaign addressed that problem by combining a revised account selection approach with content built around relevant industry needs and a regular Sales review process.

## My ownership

I was responsible for the campaign's account segmentation, audience specific website content and HubSpot reporting, working with Sales to align the targeting criteria and follow up process.

Specifically, I:

* Prepared Demandbase segments using agreed company revenue, company size and regional criteria.
* Aligned the target ideal customer profile with Sales and created exclusion lists for unsuitable segments.
* Prepared Google Ads keyword lists around relevant business problems and intent signals.
* Tailored website content to the audience lists.
* Built HubSpot dashboards showing contacts entering the CRM following campaign launch and their progression through qualification and opportunity stages.
* Held weekly alignment discussions with Sales on new accounts, leads, hand raises and campaign progress.
* Prepared a separate segment of churned customers for reengagement. Its outcomes are not included in the new customer results above.

Sales and BDR colleagues owned prospect conversations, qualification and commercial progression. I do not claim sole ownership of advertising execution, negotiations or closing the deals.

## Tools used

| Tool | Role in the campaign |
| --- | --- |
| Demandbase | Account segmentation, intent signals and engagement based prioritisation |
| Google Ads | Display advertising around relevant industry problems, supported by keyword and exclusion lists I prepared |
| Website personalisation | Audience specific content explaining relevant use cases and solutions |
| HubSpot | Contact capture, campaign reporting and visibility into qualification and opportunity progression |

## Business process flow

```mermaid
flowchart TD
    A["Reporting identifies a new business gap"]
    B["Align target criteria with Sales"]
    C["Build Demandbase audiences and exclusions"]
    D["Activate relevant ads and website content"]
    E["Review fit and engagement signals"]
    F["BDR confirms need and meeting"]
    G["Track opportunities and outcomes"]
    A --> B --> C --> D --> E --> F --> G
```

## How the campaign worked

### 1. Refresh the addressable account criteria

We reviewed the criteria used to define our addressable market: company revenue, company size and geography. Activation was restricted to EMEA and APAC because those were the regions covered by the available representatives.

I translated the agreed criteria into Demandbase segments and exclusions. This established a consistent basis for determining which accounts were worth engaging.

### 2. Prioritise accounts using fit and engagement

I refined the segments using website activity, asset engagement and intent signals. Relevant assets included whitepapers, reports and calculators. Earlier interactions through events and downloads also informed qualification.

Accounts were grouped into engagement tiers so that campaign activity and follow up could reflect their level of interest. Fit and intent were considered together rather than treating every interaction as a qualified lead.

### 3. Connect the audience to a relevant business problem

Campaign content addressed issues such as using insights in R&D, implementing an insights solution and requirements concerning EU data storage.

I prepared the keyword lists and tailored website content for the selected audiences. Display advertising directed prospects towards content explaining the relevant problem and solution, giving Marketing and BDR colleagues a more specific basis for subsequent conversations.

### 4. Make the Sales handover explicit

Accounts matching the agreed criteria and showing relevant intent were treated as marketing qualified. Intent included keyword related signals, website visits and previous event or asset engagement.

SQL status required a booked meeting and BDR confirmation of a relevant need. An ad response alone did not establish Sales readiness.

The opportunity stage followed further requirement gathering and assessment of solution fit. Commercial progression then included discussion of price and data standards.

### 5. Review the campaign with Sales every week

My HubSpot dashboards tracked contacts entering the CRM after launch and their progression. Weekly discussions with Sales covered new accounts, hand raises, qualification and campaign progress.

This connected campaign reporting with follow up decisions and gave both teams a shared view of the accounts requiring attention.

## How reporting informed a change in targeting

| Reporting and operating observation | Change made |
| --- | --- |
| Fewer deals were coming from existing clients, while new customer business was slowing. | Increased focus on identifying additional verticals and new customer opportunities. |
| The addressable market criteria had not been refreshed. | Revisited the targeting criteria with Sales and rebuilt the Demandbase segments and exclusions. |
| Existing campaign content had limited audience customisation. | Tailored advertising themes and website content to specific business problems. |
| Sales needed visibility into new engagement and qualification. | Used HubSpot dashboards and weekly reviews to discuss account progression and follow up. |

The reporting supported a change in campaign structure and Sales prospecting focus. No separate outbound response rate, productivity improvement or forecast accuracy result is claimed, because those measurements have not been established for this case study.

## Commercial progression

```mermaid
flowchart TD
    A["Larger engaged campaign audience<br/>Total not recorded here"]
    B["20 engaged accounts meeting target criteria"]
    C["7 SQL accounts<br/>Meeting booked and need confirmed"]
    D["3 opportunities"]
    E["2 won deals<br/>Approximately €500,000 combined TCV"]
    F["1 opportunity still considering"]
    A --> B --> C --> D
    D --> E
    D --> F
```

Within the 20 account fit subset, 35% progressed to SQL status. Three of the seven SQL accounts progressed to opportunities, and two of those three opportunities were won. These are descriptive ratios from a small account group, not benchmarks for future campaigns.

The outcome demonstrates a contribution across targeting, engagement, qualification and commercial follow through. The campaign was a coordinated Marketing and Sales effort; the available evidence does not isolate the incremental effect of individual channels.

## Why this example is relevant to demand generation

This work began with a commercial problem and a reporting insight. I helped turn that insight into revised audiences, practical targeting rules and content aligned with the needs of those audiences. I then maintained visibility into the resulting account progression through HubSpot and weekly Sales reviews.

The approach connects campaign operations with the decisions that matter to a demand generation team: whom to target, why an account is relevant, when a BDR should engage and whether that engagement becomes business.

## Measurement boundaries

* The named verticals and numerical targeting thresholds are not included because they have not been specified for this document.
* The campaign year, advertising spend, acquisition cost and exact deal values are not recorded here.
* The two won deals have approximately €500,000 combined total contract value. No ARR uplift, recognised revenue or ROI is calculated.
* Churned customer reengagement was a separate segment and is not included in the acquisition results.
* All diagrams reconstruct the process for explanation. They are not exports of the original systems or executable automation blueprints.

## Related implementation example

My [event registration workflow project](https://github.com/MarOpsByArun/event-registration-workflow-make) provides a separate example of integration work using Make and event platform APIs. This campaign case study follows its documentation structure: business purpose, tools, process flow and implementation explanation.
