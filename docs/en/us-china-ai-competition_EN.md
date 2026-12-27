# US-China AI Competition ── The Layers of US-China AI Competition

> **"The numbers say who is winning. The documents say who decides."** <br>
> （数字は、誰が勝っているかを語る。文書は、誰が決めているかを語る）

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Language](https://img.shields.io/badge/Language-English%20%7C%20Japanese-blue)](https://github.com/Leading-AI-IO/us-china-ai-competition)

![cover](../../assets/ogp_design.png)

<br/>

---

# Prologue: Three Reversals Inside One Report

Three numbers, placed side by side without commentary.

**74.24%.**<br/>
China's share of the 131,121 AI patents granted worldwide in 2024. The United States held 12.06%.<br>
In absolute terms, 97,990 for China against 15,920 for the United States — a gap of roughly six times.

**51.91%.**<br/>
The share of forward citations — how often those AI patents were cited by other patents.<br/>
The United States holds 51.91%, China 29.81%. This time the United States leads by a factor of 1.7.

**14.31.**<br/>
The figure for the country that ranks first in AI patents granted per 100,000 population.<br/>
That country is neither the United States nor China. It is **South Korea**.<br/>
Luxembourg follows at 12.25. China stands at 6.95 and the United States at 4.68 — neither near the top.

These three were not gathered from separate studies.<br/>
All of them appear in **the same Chapter 1** of the AI Index Report published by Stanford HAI in 2026.<br/>
The same institution, in the same year, drawing on the same database (EPO PATSTAT Global).

**Within a single indicator called "patents," changing how you count reverses the ranking three times.**

"Who is winning the US-China AI race?" — the question is asked everywhere.<br/>
But once those three numbers are lined up, it becomes clear that the question itself has broken.<br/>
Count by volume and it is China; count by influence and it is the United States; count per capita and it is South Korea.<br/>
None of these is manipulated data. All of them appear in the same report.

This book does not answer that question.<br/>
**Instead of judging which side is stronger, it describes who decides what, in each layer.**

Why take that approach?<br/>
When indicators diverge, arguing about victory conceals a prior choice: which indicator to adopt.<br/>
Whoever chooses grant counts arrives at Chinese superiority; whoever chooses citations arrives at American superiority.<br/>
**The conclusion is already contained in the selection of the metric.**

Yet something does not diverge even when indicators do.<br/>
Instruments.<br/>
The rule issued by the Bureau of Industry and Security of the U.S. Department of Commerce, effective January 15, 2026, states in figures the performance ceiling for semiconductors exportable to China and Macau.<br/>
The document published by China's State Council in December 2022 sets out an institutional design that splits data rights into three.<br/>
The statistics of the U.S. Geological Survey list China's rare-earth production at 270,000 tons.<br/>
And a footnote states that **this is not output but a production quota**.

These leave little room for interpretation. The conclusion does not change with who did the counting.<br/>
**This book reads instruments, not indicators.**

## The Layers This Book Covers, and the Ones It Does Not

This book divides the AI competition not into a single contest but into multiple layers.

```mermaid
graph TD
    A["Indicators<br/>──────<br/>the ranking reverses<br/>with what you count"] --> B["Upstream<br/>──────<br/>how much may be produced<br/>is decided by the state"]
    B --> C["Compute<br/>──────<br/>a ceiling on transferable capability,<br/>drawn as a ratio"]
    C --> D["Models<br/>──────<br/>regulation overtook the chip<br/>and reached what it produced"]
    D --> E["Data<br/>──────<br/>one side leaves ownership undecided,<br/>the other has no institution for collecting"]
    E --> F["Alliances<br/>──────<br/>the side with a roster,<br/>and the side without"]
    F --> G["People<br/>──────<br/>cannot be moved<br/>by instruments"]

    style A fill:#1F1F23,stroke:#4A4A52,color:#E8E6E1
    style B fill:#2A1416,stroke:#8F2D33,color:#F0E6E4
    style C fill:#161A2A,stroke:#3C3B6E,color:#E4E6F0
    style D fill:#161A2A,stroke:#3C3B6E,color:#E4E6F0
    style E fill:#1F1F23,stroke:#8F2D33,color:#F0E6E4
    style F fill:#1F1F23,stroke:#4A4A52,color:#E8E6E1
    style G fill:#FFFFFF,stroke:#8A8A90,stroke-width:2px,color:#0A0B0D
```

The descent runs from indicators through upstream, compute, models, data, and alliances, down to people.<br/>
Only the last layer is filled in white. **That is where the boundary lies between what can be written into instruments and what cannot.**

The layers this book does not cover should also be stated.<br/>
National shares of semiconductor manufacturing equipment.<br/>
The composition of semiconductor materials supply.<br/>
National breakdowns of rare-earth refining capacity.<br/>
Holdings of standard-essential patents specific to the AI field.<br/>
Each bears on this book's subject. But **primary sources could not be reached**.<br/>
Either only re-citations of paid market-research reports exist, or no public tabulation under a unified definition exists.

What could not be reached is not written as though it had been.<br/>
What this book does not do is stated at the outset.

## On the Handling of Sources

This book cites U.S. government documents and Chinese government documents at the same depth.<br/>
**Neither, however, is treated as neutral description.**

A U.S. Department of Commerce rule is a statement of how the U.S. side has defined its own security.<br/>
A Chinese State Council document is a statement of how the Chinese side has designed its own data institutions.<br/>
Each is an assessment by a party to the matter — a description of facts and, at the same time, a declaration of position.<br/>
This book places the two side by side, with that character made explicit.

Where a statement rests on reporting, it is marked as reporting.<br/>
Figures whose primary sources could not be reached are not stated at all.

The author has no commercial relationship with any government agency, semiconductor company, or AI lab on either the U.S. or the Chinese side, and receives no funding from either.<br/>
**This book has no position to defend.**

<br/>

---

# Chapter 1: Who Is Winning Depends on What You Count

The three numbers set out in the prologue are not a special case.<br/>
The phenomenon — change the indicator and the ranking changes — occurs everywhere anyone tries to measure the AI competition.<br/>
This chapter shows the full picture.

## What Is Being Counted Was Never Settled

What does the phrase "AI competitiveness" actually refer to?<br/>
Consider the principal indicators.

**Number of models.**<br/>
By Epoch AI's tally, the "notable models" announced in 2025 number 59 for the United States, 35 for China, and 8 for South Korea. Here the United States leads.

This figure comes with a condition, however.<br/>
As the source itself states, this is a **manually curated list**, not an exhaustive survey covering every model released worldwide.<br/>
The judgment of what counts as "notable" is what determines the number.

**Number of papers.**<br/>
Shares of AI-related papers in 2024: China 17.76%, Europe 11.05%, India 7.55%, the United States 7.29%. China holds more than twice the U.S. share.

By citation share, it reads China 20.6%, Europe 19.5%, the United States 12.6%. The ranking holds, but the gap narrows.<br/>
Narrow further to the 100 most-cited papers and a different movement appears.<br/>
The United States fell from 64 in 2021 to 46 in 2024, while China rose from 33 to 41.<br/>
**In total volume the gap is wide; among the top 100, the two are close to even.**

**Open-source activity.**<br/>
Shares of AI projects on GitHub with 10 or more stars:<br/>
United States 31.71%, other 27.63%, Europe 24.47%, China 11.01%, India 5.18%.<br/>
By cumulative stars, the United States holds 30.02M against China's 9.00M — a gap of more than three times.

Here too the source attaches a caveat.<br/>
**Chinese developers use domestic platforms such as Gitee and GitCode.**<br/>
**Measured against GitHub, therefore, China's share appears smaller than it is.**<br/>
The very place of measurement determines the result.

## The Side With More Volume and the Side With More Influence Do Not Coincide

Granting the limits of these indicators, a structure still comes into view.

Set out once more the triple reversal in patents from the prologue.

| Method of counting | Leader | Figures |
| --- | --- | --- |
| Grants (2024) | China | 74.24% (97,990) / United States 12.06% (15,920) |
| Forward-citation share | United States | 51.91% / China 29.81% |
| Grants per 100,000 population | South Korea | 14.31 / Luxembourg 12.25 / China 6.95 / United States 4.68 |

The same thing occurs with papers. In total volume China holds more than twice the U.S. share; among the 100 most-cited, the two are close to even.<br/>
**The side with more volume and the side with more influence do not coincide.**

This is not a value judgment.<br/>
Grant counts are a number produced by systems of application and examination; forward citations are a number expressing how far other research has referred to a given patent.<br/>
**They measure different things.** The former measures activity, the latter influence.<br/>
Nothing in the data licenses calling either one the "true" measure of strength.

(Added on December 28, 2026)

The figure of 15,920 for the United States is taken from a chart in the source (15.92 thousand).<br/>
The body text of the same source gives the U.S. count as 15,290. **Within a single report, the chart and the text disagree.**<br/>
This book uses the figure in the chart. Whichever is taken, China leads, and by more than six times.

## Change the Denominator and a Non-Participant Takes the Lead

That South Korea leads on a per-100,000-population basis is not a mere footnote.

It shows that **framing this question as a bilateral matter is itself a choice.**<br/>
Count in absolute terms and the country of 1.4 billion and the country of 300 million rise to the top.<br/>
Count per capita and South Korea, Luxembourg, and Switzerland come up.<br/>
Neither method is wrong.<br/>
But which one is adopted changes the very frame of whose competition this is.

The same structure recurs in the talent layer.<br/>
As of 2025, AI authors and inventors number 220,520 in the United States, 50,460 in India, and 48,520 in Germany — an overwhelming U.S. lead.<br/>
Yet per 100,000 population, Switzerland at 110.45 and Singapore at 109.51 take the lead, with the United States at 64.84.

Chapter 7 returns to this point.<br/>
Here it is enough to confirm that **the structure by which the choice of denominator determines the ranking appears in patents and in talent alike.**

## Which Is Why Stacking Indicators Yields No Answer

One conclusion follows from all of the above.

The intuition that adding more indicators improves accuracy does not hold in this domain.<br/>
Model counts, paper counts, patent grants, citations, GitHub stars, per-capita figures — each returns a different ranking.<br/>
One could synthesize them all into a single composite ranking, but the weights assigned in doing so are **a judgment by the compiler, not a measurement.**

What, then, should one look at?

This book's answer is not indicators but **instruments**.<br/>
Which side is stronger changes with the method of counting.<br/>
But **how China altered the elements subject to export controls in April and again in October**,<br/>
and **the figures at which the United States drew the line for semiconductors bound for China**,<br/>
do not change with the method of counting. They are written in documents.

From the next chapter, this book reads those instruments.<br/>
The first descent is into the layer that looks farthest from AI and is in fact the most upstream.

### References

1. Stanford University Human-Centered Artificial Intelligence (HAI), "2026 AI Index Report, Chapter 1: Research and Development" (2026)<br/>
   <https://hai.stanford.edu/ai-index/2026-ai-index-report/research-and-development>
2. Stanford HAI, "AI Index Report 2026" (AI patent data compiled from EPO PATSTAT Global; notable models from Epoch AI; talent data from Zeki Data)<br/>
   <https://hai.stanford.edu/ai-index/2026-ai-index-report>
3. U.S. Geological Survey, "Mineral Commodity Summaries 2026: Rare Earths" (China 2025 output 270,000 tons; footnote 14 states this is a production quota)<br/>
   <https://pubs.usgs.gov/periodicals/mcs2026/mcs2026-rare-earths.pdf>
4. Bureau of Industry and Security, U.S. Department of Commerce, "Revision to License Review Policy for Advanced Computing Commodities," Federal Register Vol.91 No.10, pp.1684-1689 (effective January 15, 2026; FR Doc 2026-00789)<br/>
   <https://www.govinfo.gov/content/pkg/FR-2026-01-15/html/2026-00789.htm>
5. State Council of the People's Republic of China, "Opinions of the CPC Central Committee and the State Council on Building Basic Data Systems to Better Leverage the Role of Data Elements" (published December 19, 2022)<br/>
   <https://www.gov.cn/zhengce/202212/content_6720768.htm>

<br/>

---

# Chapter 2: How Much May Be Produced Is Decided by the State

Begin at the place that looks farthest from AI.<br/>
Underground.

## The Figure of 69% of the World

Take rare-earth mine production from the "Mineral Commodity Summaries" published by the U.S. Geological Survey (USGS) in 2026.<br/>
Units are metric tons of rare-earth oxide equivalent.

| Country | 2024 | 2025 |
| --- | --- | --- |
| **China** | 270,000 | **270,000** |
| United States | 45,500 | 51,000 |
| Australia | 29,000 | 29,000 |
| Burma | 27,000 | 22,000 |
| Thailand | 2,100 | 4,800 |
| Vietnam | 300 | 150 |
| **World total** | 380,000 | **390,000** |

Of the 2025 world total of 390,000 tons, China accounts for 270,000.<br/>
That is 69.2%. The gap to the second-place United States at 51,000 tons is more than fivefold, and every other country is an order of magnitude smaller.

This figure is cited without fail whenever Chinese dominance in rare earths is discussed.<br/>
But something most articles quoting this table never mention sits on the same page.

## Reading Footnote 14

The USGS attaches a footnote to China's figure.<br/>
It states that these 270,000 tons are **a production quota rather than output**, and that they **do not include unreported production**.

The difference is decisive.<br/>
The 51,000 tons for the United States is a "reported" value — the amount actually produced and reported.<br/>
Australia's 29,000 tons is likewise an estimate of production.<br/>
But China's 270,000 tons is **not what was extracted. It is the amount the state decided may be produced.**

This is not a fine point.<br/>
A figure accounting for 69% of world rare-earth production is **an administrative decision wearing the face of a measurement.**<br/>
Whether actual extraction exceeds the quota or falls short of it, what appears in the statistics is the quota.<br/>
The USGS publishes it knowing this, and says so in the footnote.

The proposition "China holds seventy percent of the world" is correct.<br/>
But that seventy percent exists not as a result of geology but as **an administrative allocation.**

## Who Receives It, and When, Are Also Decided

If only the quantity were decided, this would be one more form of resource policy.<br/>
But in 2025 China used the same framework to move **who receives it and when** as well.

Follow the chronology as the USGS has organized it on the U.S. record.

**April 2025.**<br/>
Samarium, gadolinium, terbium, dysprosium, lutetium, scandium, yttrium —<br/>
export controls were tightened on seven elements, covering alloys, compounds, metals, and oxides.

**October 2025.**<br/>
Five more elements were added: europium, holmium, erbium, thulium, ytterbium.<br/>
The controlled list expanded to twelve elements.

**November 2025.**<br/>
The measures covering the five elements added in October were **suspended for one year.**

**The April measures were not suspended.**<br/>
Controls on the seven elements remained in force, and in their place the **issuance of general export licenses** began for selected exporters.

These four stages, set out in one figure.

```mermaid
graph TD
    A["April 2025<br/>──────<br/>controls tightened on 7 elements<br/>Sm・Gd・Tb・Dy・Lu・Sc・Y"] --> B["October 2025<br/>──────<br/>5 elements added<br/>Eu・Ho・Er・Tm・Yb<br/>list expands to 12"]
    B --> C["November 2025<br/>──────<br/>only the October additions<br/>suspended for one year"]
    A --> D["April measures remain in force<br/>──────<br/>issuance of general<br/>export licenses begins"]
    C --> E{"What remains<br/>──────<br/>quantity, scope, timing, recipient<br/>all of them adjustable"}
    D --> E

    style A fill:#2A1416,stroke:#8F2D33,color:#F0E6E4
    style B fill:#2A1416,stroke:#8F2D33,color:#F0E6E4
    style C fill:#1F1F23,stroke:#4A4A52,color:#E8E6E1
    style D fill:#1F1F23,stroke:#4A4A52,color:#E8E6E1
    style E fill:#FFFFFF,stroke:#8A8A90,stroke-width:2px,color:#0A0B0D
```

What was suspended was only the October addition.<br/>
The controls as a whole were neither relaxed nor withdrawn.<br/>
**Which elements, until when, and against whom** are each being operated individually.

## Not Relaxation, but Resolution

Read this movement as "relaxation brought about by progress in US-China dialogue" and the structure is misread.

Relaxation would lift the controls across a surface.<br/>
That is not what happened.<br/>
Of twelve elements, five were halted for one year. The remaining seven were left in place.<br/>
And alongside that, a separate channel was opened — **a general license through which only selected firms may pass.**

Choose what to halt, delimit for how long, designate who may pass.<br/>
**The controls are coming to operate at a finer grain.**

And nowhere in these four stages does any physical or economic factor appear — no increase in extractable reserves, no fall in demand.<br/>
What moves is administrative judgment alone.

As confirmed in Chapter 1, the indicators of AI competition change their ranking with the method of counting.<br/>
But what happens in this layer is not a question of counting.<br/>
It is a fact recorded in documents: **a figure accounting for 69% of the world is an administrative allocation, and the recipients and timing of that allocation are being operated one by one.**

(Added on November 1, 2026)

## The Suspension Deadline Also Moved Outside the Announcements

The October additions suspended for one year in November 2025 reach the end of their suspension on November 10, 2026.<br/>
At the regular press conference on April 9, 2026, Ministry of Commerce Spokesperson He Yadong restated that deadline.

> 根据中美吉隆坡经贸磋商共识，中方2025年10月9日公布的相关出口管制等措施，暂停实施至2026年11月10日。<br/>
> (Based on the consensus of the China-U.S. economic and trade consultations in Kuala Lumpur, the relevant export control and other measures announced by China on October 9, 2025 are suspended until November 10, 2026.)

On September 24, 2026, a U.S.-China summit was held in Washington.<br/>
The list published by China's Ministry of Foreign Affairs on September 26, "中美达成八点成果共识" (China and the U.S. reach consensus on eight outcomes), includes "延期吉隆坡经贸磋商成果" (extending the outcomes of the Kuala Lumpur economic and trade consultations).<br/>
On the U.S. side, Treasury Secretary Bessent was reported as saying the extension runs to January 10, 2027.<br/>
However, **as of November 1, 2026, this book has not confirmed any Ministry of Commerce announcement that rewrites the suspension deadline.**

The White House fact sheet published on September 25 writes the following about rare earths.<br/>
The United States and China continue to work on U.S. concerns regarding supply chain shortages related to rare earths and other critical minerals, with the goal of **ensuring shipment levels return to appropriate levels.**

This chapter read China operating quantity, scope, timing, and counterparties one by one.<br/>
What moved in the autumn of 2026 was **the deadline.**<br/>
And that deadline moved not in an announcement but in a summit outcome document and a minister's remarks.<br/>
Which measures legally apply after November 10 — this book does not judge that until an announcement is issued.

(Added on November 23, 2026)

## The Announcement Came Out Dated the Day Before the Deadline

In the previous section, this book withheld judgment.<br/>
As of November 1, 2026, it had not confirmed any Ministry of Commerce announcement rewriting the suspension deadline.

That announcement has been issued.<br/>
**Ministry of Commerce and General Administration of Customs Announcement No. 58 of 2026.** The General Administration of Customs is China's customs authority. The announcement is dated November 9, 2026.<br/>
Its text is a single sentence, providing as follows.<br/>
The implementation of six announcements published on October 9, 2025 (MOFCOM and GAC Announcements Nos. 55, 56, 57, and 58 of 2025, and MOFCOM Announcements Nos. 61 and 62 of 2025) continues to be suspended from November 11, 2026 to January 10, 2027.<br/>
The six are the series of export control announcements China issued on October 9, 2025. The addition of five elements in October read in this chapter falls among that day's measures.

The extended deadline is January 10, 2027.<br/>
It matches the date Treasury Secretary Bessent was reported as having given.<br/>
**Past November 10, the suspension of the October additions continues, according to the announcement.**

Meanwhile, this announcement does not touch the April 2025 measures.<br/>
Choosing what to stop and delimiting how long to stop it — the form this chapter read has not changed, even in an announcement that extends a deadline.

On the same day, November 9, 2026, a suspension was also extended in the United States, to the same deadline of January 10, 2027.<br/>
What is suspended there is a rule extending export controls to affiliates. It is read in the addendum to Chapter 3.

(Added on December 23, 2026)

## Two Suspensions Expire on the Same Day

The suspension runs until January 10, 2027. Counting from December 22, 2026, nineteen days remain.

On December 15, 2026, the U.S. and Chinese leaders met in Miami and dined together.<br/>
Rare earths and an extension of the trade truce were reportedly discussed.<br/>
But the record of the meeting published by the Chinese side mentions neither rare earths nor the suspension deadline (see the addendum to the Final Chapter).<br/>
**As of December 22, 2026, this book has not confirmed any announcement extending the suspension beyond January 10.**

Last time, the announcement came out dated the day before the deadline.<br/>
This time, too, the matter may stay open until the last moment.<br/>
And January 10 is also the deadline for the Affiliates Rule that the United States is holding in suspension (see the November 23 addendum to Chapter 3).<br/>
The controls China has suspended and the controls the United States has suspended reach their deadline on the same day.

(Added on December 28, 2026)

## The Agreement Now Runs to July. The Date in the Announcements Has Not Yet Moved

On December 23, 2026, U.S. Treasury Secretary Bessent and Trade Representative Greer announced that the two countries had agreed to extend their trade truce by six months, to July 10, 2027.<br/>
The next day, December 24, China's Ministry of Commerce announced the same agreement. Its announcement contains this sentence.

> 双方将根据各自国内程序，适时公布落实延期的相关公告。<br/>
> (Both sides will, in accordance with their respective domestic procedures, publish at an appropriate time the announcements implementing the extension.)

The extension has been decided. The announcements that carry it out are still to come.

```mermaid
graph TD
    A["Agreement<br/>──────<br/>Announced<br/>December 23 and 24<br/>New deadline:<br/>July 10, 2027"] --> B["China's announcement<br/>──────<br/>Suspension of controls on<br/>rare earths and other items<br/>Deadline still January 10"]
    A --> C["U.S. Federal Register<br/>──────<br/>Suspension of the<br/>Affiliates Rule<br/>Deadline still January 10"]
    B --> D["Documents that<br/>rewrite the deadline<br/>──────<br/>Not confirmed<br/>as of December 27"]
    C --> D

    style A fill:#1F1F23,stroke:#4A4A52,color:#E8E6E1
    style B fill:#2A1416,stroke:#8F2D33,color:#F0E6E4
    style C fill:#161A2A,stroke:#3C3B6E,color:#E4E6F0
    style D fill:#FFFFFF,stroke:#8A8A90,stroke-width:2px,color:#0A0B0D
```

Last time, things happened in the same order. The extension was announced in September, and the formal announcement came out dated November 9, the day before the deadline.

The intention to extend had been stated before December 23. At a press conference on December 17, a spokesperson for China's Ministry of Commerce said that the two sides would carry out a further extension of the joint arrangement. The addendum of December 23 did not mention this remark. It is supplied here.

Accounts of what the extension covers do not agree.<br/>
A senior U.S. administration official reportedly said that the agreement is narrow and does not cover export controls.<br/>
But the fact sheet the White House published on November 1, 2025 lists the suspension of the Affiliates Rule as a U.S. commitment (see the November 23 addendum to Chapter 3). China's Ministry of Commerce, too, named the same commitment as part of the agreement on October 30, 2025. The Affiliates Rule is an export control rule.<br/>
This book does not judge which account applies to the present extension.<br/>
**The place to check is not a remark. It is the announcements and the Federal Register notice due by January 10.**

## China Imposed Fines for Unlicensed Exports

On December 23, 2026, China's Ministry of Commerce announced administrative penalties against two Japanese-invested companies in China.<br/>
The reason given is that they evaded export controls and exported large quantities of gallium metal without a license.

| Company | Fine |
| --- | --- |
| Shin-Etsu (Changting) Technology (信越（长汀）科技) | About 445 million yuan |
| Ganzhou Santoku Rare Earth Industries (赣州三德稀土产业) | 73.5518 million yuan |

Their illegal gains will also be confiscated. The fines are reported to be the largest on record.<br/>
Gallium is not a rare earth. But it is a semiconductor material, and one China requires a license to export.<br/>
The finding of a violation is that of China's Ministry of Commerce. This book does not judge whether it is correct.

This chapter read that China decides the quantity, scope, timing, and recipients of what may be released.<br/>
**Companies found to have broken the terms it set have been punished.** The terms are not merely written.

## What Is Decided Upstream Becomes Invisible Downstream

Rare earths may not look like a story about AI.<br/>
But what is decided in this layer appears in none of the layers below it.

Neither the metrics of semiconductor performance, nor model benchmarks, nor data-center capacity show "to whom, and on what terms, permission to release the material was granted."<br/>
Conditions are written upstream; downstream, only the results are observed as numbers.

**The proliferation of indicators seen in Chapter 1 sits downstream of this structure.**<br/>
The ranking changes whatever you count because everything being counted sits beneath conditions written upstream.

How finely, then, are those conditions written?<br/>
The next chapter reads instruments that placed a ceiling not on quantity but **on capability itself.**

### References

1. U.S. Geological Survey, "Mineral Commodity Summaries 2026: Rare Earths" (world production, country breakdown, footnote 14 on China's figure, and the 2025 export-control chronology)<br/>
   <https://pubs.usgs.gov/periodicals/mcs2026/mcs2026-rare-earths.pdf>

(Added on November 1, 2026)

2. Xinhua (Ministry of Commerce regular press conference, remarks by Spokesperson He Yadong, April 9, 2026; measures announced October 9, 2025 suspended until November 10, 2026)<br/>
   <https://www.news.cn/fortune/20260409/4dd5e2914dd34dd6ad48867d56b49f8c/c.html>
3. Ministry of Foreign Affairs of the People's Republic of China, "中美达成八点成果共识" (September 26, 2026)<br/>
   <https://www.mfa.gov.cn/zyxw/202609/t20260926_12031616.shtml>
4. The White House, "Fact Sheet: President Donald J. Trump Advances a Fair and Reciprocal Relationship with China While Hosting Historic State Visit" (September 25, 2026)<br/>
   <https://www.whitehouse.gov/fact-sheets/2026/09/fact-sheet-president-donald-j-trump-advances-a-fair-and-reciprocal-relationship-with-china-while-hosting-historic-state-visit/>
5. Bloomberg Government, "Bessent Says US, China Extend Their Trade Truce to Jan. 10" (September 23, 2026; press report)<br/>
   <https://news.bgov.com/international-trade/bessent-says-us-china-agreed-to-extend-trade-truce-to-jan-10>

(Added on November 23, 2026)

6. Ministry of Commerce and General Administration of Customs of the People's Republic of China, "商务部、海关总署公告2026年第58号 公布继续暂停实施商务部、海关总署公告2025年第55号、56号、57号、58号及商务部公告2025年第61号、62号的决定" (November 9, 2026; continued suspension of Announcements Nos. 55, 56, 57, 58, 61, and 62 of 2025 from November 11, 2026 to January 10, 2027)<br/>
   <https://www.mofcom.gov.cn/zwgk/zcfb/art/2026/art_91466027f465467985942a639a9485f4.html>
7. Japan External Trade Organization (JETRO), "中国、米中合意に基づく各種措置の暫定停止を2カ月延長" (China extends the provisional suspension of measures based on the U.S.-China agreement by two months; November 13, 2026; Business Short News)<br/>
   <https://www.jetro.go.jp/biznews/2026/11/dfd9100d347161f5.html>

(Added on December 23, 2026)

8. Embassy of the People's Republic of China in the United States of America, "习近平出席美国总统特朗普举行的晚宴" (posted December 16, 2026; record of the December 15 meeting; no mention of rare earths or the suspension deadline)<br/>
   <https://us.china-embassy.gov.cn/zgyw/202612/t20261216_12080788.htm>
9. 新加坡新闻 (xinjiapo.news), "特朗普与习近平会后举行私人晚宴，美中贸易休战期限临近" (December 2026; rare earths and an extension of the trade truce discussed; press report citing a person familiar with the matter)<br/>
   <https://www.xinjiapo.news/news/456306>

(Added on December 28, 2026)

10. Ministry of Commerce of the People's Republic of China, "中美就吉隆坡经贸磋商联合安排延期达成共识" (December 24, 2026; extension to July 10, 2027, with implementing announcements to be published at an appropriate time)<br/>
   <https://www.mofcom.gov.cn/syxwfb/art/2026/art_53ed777ad568450b8ea17c31a795f9f1.html>
11. Reuters (published by U.S. News), "US, China Agree to Extend Trade Truce for Six Months Despite Chip Tensions" (December 23, 2026; announcement by Treasury Secretary Bessent and Trade Representative Greer; remark by a senior U.S. administration official that export controls are not covered; press report)<br/>
   <https://www.usnews.com/news/top-news/articles/2026-12-23/us-and-china-agree-on-6-month-extension-of-busan-trade-pact>
12. Xinhua, "商务部：中美将落实吉隆坡经贸磋商联合安排进一步延期" (December 17, 2026; remarks by the Ministry of Commerce spokesperson at a press conference)<br/>
   <https://www.news.cn/20261217/f13f471895214ada9c6470901d11696d/c.html>
13. People's Daily, "商务部新闻发言人就中美吉隆坡经贸磋商联合安排答记者问" (October 30, 2025; one-year U.S. suspension of the Affiliates Rule and one-year Chinese suspension of the October 9 measures)<br/>
   <https://www.peopleapp.com/column/30050638508-500007174396>
14. Ministry of Commerce of the People's Republic of China, "商务部新闻发言人就两起行政处罚案答记者问" (December 23, 2026; penalties against two Japanese-invested companies, unlicensed export of gallium metal, amounts of the fines)<br/>
   <https://www.mofcom.gov.cn/syxwfb/art/2026/art_ab3ef3ab357b4dfeb4eafbeacdf9ee71.html>
15. The Japan Times, "China imposes record fines on Japan firms over mineral exports" (December 23, 2026; English names of the two companies; the fines being a record; press report)<br/>
   <https://www.japantimes.co.jp/business/2026/12/23/companies/china-fines-japan-firms-mineral-exports/>

<br/>

---

# Chapter 3: A Ceiling on Transferable Capability, Drawn as a Ratio

What the previous chapter read was a mechanism deciding the "quantity" that may be released.<br/>
What this chapter reads is a mechanism deciding the "capability" that may be transferred.

## On January 15, 2026, the Premise of Review Changed

A final rule published by the Bureau of Industry and Security (BIS) of the U.S. Department of Commerce took effect on January 15, 2026.<br/>
Federal Register Vol.91 No.10, pp.1684-1689. Document number FR Doc 2026-00789, Docket 260112-0028, RIN 0694-AK43.

What this rule changed was the premise of review itself.<br/>
Its scope is certain advanced semiconductors bound for China and Macau.<br/>
The license review policy shifted from the prior **presumption of denial** to **case-by-case** review.

It is a change that reads as "the controls have been relaxed."<br/>
But read the instrument and something is written there that the word relaxation cannot hold.

## What Qualifies as "Transferable"

The products eligible for case-by-case review are delimited by performance.

**TPP (Total Processing Performance) under 21,000**, and **total DRAM bandwidth under 6,500 GB/s.**<br/>
The definition of TPP sits in Technical Note 2 to 3A090.a/b of the Export Administration Regulations.<br/>
The instrument names as its examples the **NVIDIA H200 or AMD MI325X.**

The ceiling on what may be transferred is thus fixed by two figures.<br/>
Compute performance, and memory bandwidth. Only products falling below both enter the arena of individual review.

Up to this point, it can be understood as a control drawing a performance ceiling.<br/>
But the instrument contains one further criterion, separate from performance.

## The Ceiling Was Drawn as a Ratio, Not a Unit Count

Read the condition at (dd)(1)(iii) of the rule.

The **aggregate TPP** of advanced-node integrated circuits exported to China and Macau must be **no more than 50% of the aggregate TPP shipped to U.S. customers for U.S. domestic end use** for the same product.

**This is not a unit count.**<br/>
It is not a ceiling on how many may be sold. It is a structure in which **the total compute performance that may be supplied to China is determined in lockstep with how much has been supplied domestically in the United States.**

Consider what this design produces.<br/>
If domestic U.S. shipments rise, the amount that may go to China rises. If domestic shipments fall, the amount that may go to China falls.<br/>
**The ceiling for China is set not by circumstances on the Chinese side but by supply performance on the U.S. side.**

The standard of the control lies outside the party being controlled.

## Who Measures Is Also Decided by the Instrument

Having set numerical standards in TPP and DRAM bandwidth, the rule raises the question of who measures those numbers.<br/>
Paragraph (dd)(3) prescribes the measuring party as well.

The requirements are several.<br/>
* The testing laboratory must be **headquartered in the United States.**
* It must **not be under the control of capital from a D:5 group country or Macau.**
* **Testing must be conducted within the U.S. customs territory.**
* It must hold no equity or financial interest in any party to the transaction.
* It must be able to draw a representative sample from the shipment batch.
* And before export, it must submit to BIS a certificate verifying the performance specifications.

Further, the rule states this.<br/>
BIS may revoke a testing laboratory's qualification at any time, for any reason. <br/>
Upon revocation, case-by-case treatment ceases for any exporter relying on that laboratory.

This single sentence carries considerable weight.<br/>
The performance ceiling is published as figures. But the qualification to measure those figures can be revoked by the administration at will.<br/>
**The standard is public; the authority to apply the standard is reserved.**

It has the same shape as the rare-earth structure seen in the previous chapter.<br/>
There, the ceiling on quantity is public, but to whom and when it is released is operated case by case.<br/>
Here, the ceiling on performance is public, but who may measure it can be revoked at any time.

## Where Presumption of Denial Was Left in Place

The shift to case-by-case was not applied to everything.

For exports to companies **headquartered or parented in Macau or a D:5 group country, the presumption of denial is maintained.**<br/>
In addition, eight countries are enumerated as subject to remote end-user declaration: Belarus, China, Cuba, Iran, Macau, North Korea, Russia, and Venezuela.

A shift in review policy and the maintenance of presumption of denial coexist within the same rule.<br/>
**What moved was the performance classification of products, not the classification of covered parties.**

(Added on November 1, 2026)

## The Licenses Were Granted. But the Receiving Side Wrote Terms, Too

Under this rule, how many chips actually went to China?<br/>
The quarterly report NVIDIA filed with the U.S. Securities and Exchange Commission on August 26, 2026 (Form 10-Q, for the quarter ended July 26, 2026) contains the party's own account.

* The U.S. government granted licenses that would allow NVIDIA to ship small amounts of H200 products to specific China-based customers.
* But those sales were **restricted by the PRC government**, and NVIDIA has been unable to sell all the products for which it holds licenses.
* As demand for H200 diminished, NVIDIA incurred **a $0.4 billion charge** in the first half of fiscal year 2027 for excess inventory and purchase obligations.
* Shipments since then have been **a fraction** of those allowed, accounting for **less than 1%** of Data Center revenue in the most recent quarter.
* The licenses require the H200s to go through **an inspection process in the United States** before shipment. As a result, H200s shipped under the program are subject to **a 25% tariff upon importation into the United States.**

The 50% ceiling read in this chapter is a ceiling on how much may go to China.<br/>
But a ceiling does not decide how much actually flows.<br/>
**Against the amount the United States wrote as "this much may go," China layered the term "it may not be bought."** <br/>
NVIDIA itself discloses this.

And one more thing.<br/>
Before going to China, the chips enter the United States once, for inspection. At that entry, a tariff is levied.<br/>
**A condition on export is generating a tariff on import.**

(Added on November 23, 2026)

## Outside the Line, There Was a Third-Country Company

Of the January rule, this chapter wrote: "What moved was the performance classification of products, not the classification of covered parties."<br/>
In November 2026, that classification of covered parties came to the center of a case.

It began with reports about NVIDIA.<br/>
In November 2026, it was reported that Jensen Huang, NVIDIA's founder and CEO, had been a target of foreign intelligence activity.<br/>
On November 8, NVIDIA's board of directors announced that, in response to these reports, it would open an independent investigation; on November 11, it accepted Jensen Huang's resignation.<br/>
The Associated Press article relaying the allegations names a Singaporean company, Megaspeed, and its former CEO.<br/>
What the reports say, and what has not been established, are set out separately in the addendum to Chapter 7. This chapter reads where Megaspeed stands relative to the lines drawn by export controls.

Megaspeed is a company incorporated in Singapore (Singapore Ministry of Home Affairs).<br/>
Alice Huang, its then-CEO and Chairperson and one of its key controllers, is a Hong Kong resident and was not based in Singapore (ibid.).<br/>
None of the public-agency documents this book has confirmed describes the company's business. What they describe is suspected diversion of semiconductors and declarations relating to server purchases.

The D:5 group is the group of countries that the U.S. export control regulations designate as subject to a U.S. arms embargo; it includes China and Russia, among others. Macau is treated separately in the regulations.<br/>
Singapore is not in the D:5 group.<br/>
So long as the line is drawn by the location of headquarters, a Singaporean company sits outside the scope in which the January rule maintained presumption of denial.<br/>
This book does not judge who substantively controls the company (see the addendum to Chapter 7).<br/>
What is read here is what the U.S. and Singaporean authorities each wrote about a company standing outside that line.

The U.S. Department of Commerce and Department of Justice issued a joint statement on November 16, 2026.<br/>
The statement says the investigation of the company had attracted significant public attention in the past week, and that it was issued to address inaccurate information circulating in public reporting.<br/>
Noting that they do not normally comment on ongoing investigations, they made the following sequence public.

* In 2024, Commerce became aware of activity suggesting the diversion of semiconductors and opened an investigation into Megaspeed for possible export control violations.
* In May 2025, Commerce investigators requested from NVIDIA records of its direct and indirect sales to Megaspeed.
* In June 2025, NVIDIA placed Megaspeed on its "no sell" list.
* In the same June, BIS agents, working with Singaporean law enforcement, conducted an on-site end-use check at Megaspeed and interviewed its then-CEO, Alice Huang.
* Since then, the Department of Justice has led a criminal investigation.

The statement announces no indictment. Nor does it mention the Entity List (the list on which the U.S. Department of Commerce names foreign companies, organizations, and others to whom exports require an individual license).<br/>
What it writes goes only as far as a policy: if criminal conduct occurred, it will be pursued to the full extent of the law.

Singapore's Ministry of Home Affairs, in a release on November 12, 2026, wrote about the same company from its own side.

* In February 2025, the Singapore Police Force and Singapore Customs independently opened an investigation into several companies, including Megaspeed, and their key officers. The suspicion is false declarations relating to server purchases.
* The servers were purchased by the companies under investigation and, without entering the Singapore market, were exported via Singapore to Malaysia. What the police are examining is whether they were then moved from Malaysia to another destination, contrary to the declarations made in Singapore.
* Regarding Alice Huang (Huang Le), the police concluded in February 2026 that there was insufficient evidence to establish that she had committed an offence relating to the declarations under investigation. They did find that she had knowingly provided inaccurate information to downplay her role, administered a stern warning, and barred her from re-entering Singapore.
* The release states explicitly that she was not investigated on suspicion of espionage.
* Investigations into Megaspeed and six other individuals continue.

And the release sets out a position on export controls.<br/>
**Singapore does not enforce unilateral export controls imposed by other countries.**<br/>
It does, however, expect companies to take such controls into account in their international transactions, and it will not tolerate the use of a nexus to Singapore to circumvent other countries' export controls through fraud or other illicit means.

Set the two documents side by side, and the objects of investigation differ.<br/>
What the United States is examining is possible violations of U.S. export controls.<br/>
What Singapore is examining is false declarations made in Singapore.<br/>
**Terms written by the United States are not enforced as law in a third country.** The Singapore government itself says so.

On the route by which the chips moved, and in what quantity, there are multiple press reports.<br/>
According to Kyodo News, relaying a report by the UK's Financial Times, Chinese companies subject to export controls used U.S. affiliates outside the controls, and those affiliates sold NVIDIA semiconductors to Megaspeed's side.<br/>
This book has not reached primary sources corroborating that report. **It does not record the details of the route or the amounts.**<br/>
What can be confirmed goes only as far as this: U.S. and Singaporean authorities are each continuing investigations under separate laws.

## The Rule That Would Extend the Line to Affiliates Has Been Suspended

The line around covered parties is drawn in two ways.<br/>
One is the location of headquarters and parent companies. As read in this chapter, presumption of denial is maintained for companies headquartered or parented in Macau or a D:5 group country.<br/>
The other is naming. Exports to parties named on the Entity List require an individual license.

Naming has a place it cannot reach:<br/>
affiliates whose names are not on the list.

On September 30, 2025, BIS published in the Federal Register an interim final rule filling that gap (90 FR 47201, meaning Volume 90 of the Federal Register, page 47201; the same format is used below).<br/>
An interim final rule takes effect without a prior comment period and accepts comments after it takes effect.<br/>
It applies the same restrictions as the list to **entities 50% or more owned**, directly or indirectly, individually or in the aggregate, by entities on the Entity List.<br/>
It draws the line not by name but by tracing ownership.

But this rule was suspended for one year from November 10, 2025 (90 FR 50857).<br/>
The White House fact sheet on the U.S.-China agreement, published on November 1, 2025, places two things side by side in the same document.<br/>
The United States will suspend implementation of this rule for one year. China will suspend implementation of the export controls on rare earths and other items it announced on October 9, 2025.<br/>
**The rule extending the line to affiliates was suspended as a pair with the rare earth controls.**

And on November 9, 2026, the suspension was extended to January 10, 2027 (91 FR 70789).<br/>
The reason for the extension is not written in the text of the Federal Register notice.<br/>
On the same date, China's Ministry of Commerce and General Administration of Customs issued an announcement extending the suspension of the October 9 measures to January 10, 2027 (see the addendum to Chapter 2).

Naming has not moved either.<br/>
Treasury Secretary Bessent was reported as saying on the U.S. channel CNBC on November 13, 2026, that four agencies, including the Treasury, had supported placing Megaspeed on the Entity List for months, but that the authority to decide rests with the Department of Commerce.

**The rule that traces ownership has been written. Having been written, it has been suspended.**<br/>
This chapter wrote that the standard is public but the authority to apply the standard is reserved.<br/>
The same form appears here. The authority to write a provision extending the line and the authority to suspend it are held by the same side.

## A Line Drawn on Data Centers by the Quantity of Compute

On November 19, 2026, a new BIS interim final rule was published in the Federal Register and took effect the same day.<br/>
"Addressing Remote Access to Advanced Semiconductors." Federal Register Vol.91 No.222, pp.74970-74999; FR Doc 2026-23529, Docket 261116-0005, RIN 0694-AK50.<br/>
It was submitted to the Federal Register on November 16 — the same day Commerce and Justice issued their joint statement.

The newly created §744.24 provides as follows.

Where one has "knowledge" that advanced semiconductors or other items are destined for a certain data center, they may not be exported, reexported, or transferred (in-country) without a license.<br/>
The data centers covered are those that provide, or will provide, access to compute of **more than 12,000,000 in aggregate TPP** to companies headquartered in Macau or a D:5 group country, or whose ultimate parent is headquartered there.<br/>
"Knowledge" here, as defined in the export control regulations, includes not only positive knowledge but also awareness of a high probability.<br/>
Whether access is provided directly or indirectly does not matter.<br/>
Nor does the location of the data center. The provision says: to any destination worldwide.<br/>
Multiple data centers linked by networks and operating as one are counted together.<br/>
License applications are reviewed case by case.

The yardstick that separates covered parties has not changed from the January rule: the location of the headquarters and of the ultimate parent.<br/>
In the preamble (the explanation of purpose and reasons placed before the regulatory text), BIS calls this control a logical extension of existing controls.

The control it extends is also described in the preamble.<br/>
Since October 2023, there had been a control to prevent companies headquartered in China and elsewhere from continuing to train AI models by placing cloud or data-center capacity in other countries (§744.23).<br/>
According to BIS, that control reaches cases such as where such a company is the primary user of a data center's compute (more than 50% of the total).<br/>
The new §744.24 does not ask whether a company is the primary user. It draws the line by whether the compute reaching companies in China and elsewhere exceeds 12,000,000 in aggregate TPP.<br/>
**What changed is not where the line sits but the yardstick by which it is drawn.** The line is drawn not by who mainly uses the compute, but by how much compute passes to them.

The rule also draws a line on changes after export.<br/>
If, after the initial export, a data center begins providing this quantity of compute to companies in China and elsewhere, the data center's operator or others must obtain a license at that point (preamble; §744.24(e)).<br/>
This prohibition extends even to persons who were not parties to the initial export (Note 1 to §744.24(a)(1)).

The same rule names five countries:<br/>
Indonesia, Malaysia, Singapore, Thailand, and Brazil. Exports of advanced semiconductors to these countries now require a license.<br/>
As the reason, the rule cites a higher-than-usual risk of diversion.<br/>
However, where the recipient is headquartered in the United States, or its ultimate parent is headquartered in the United States, no license is required, provided the exporter submits monthly reports.

One of the notes states who bears the obligation to verify (Note 3 to §744.24(a)(1)).<br/>
Suppliers are expected to obtain, and be able to produce, information on the customer due diligence a data center has performed.<br/>
That due diligence includes whether the data center's customers are directly or indirectly owned or controlled by persons of Macau or a D:5 group country.<br/>
Where a data center does not or cannot provide the information, this is treated as a "red flag," and unless the supplier resolves it, the supplier is presumed to have had "knowledge."<br/>
The rule's summary asks each of data centers, foreign foundries, and chip exporters to conduct customer due diligence.

The line drawn by the January rule also remains in the amended text.<br/>
For end users in China and Macau, products with TPP below 21,000 and DRAM bandwidth below 6,500 GB/s are subject to case-by-case review, conditioned on submitting the information specified in (dd).<br/>
Other applications for D:5 group countries and Macau, and applications for companies headquartered or with an ultimate parent headquartered there, remain under presumption of denial (amended §742.6(b)(10)(iii)(A)(2)).

Note that in its text this rule uses "Super Intelligence (SI)" in place of "AI," following Executive Order 14434 (see the Final Chapter).

This book does not judge any causal link between this rule and the Megaspeed investigation. The full text of the rule does not mention any individual case.<br/>
What can be confirmed is the content of the provisions.<br/>
The January rule drew a ceiling on the capability that may be transferred to China.<br/>
The November rule drew a line on who may be allowed to use capability placed outside China.

(Added on December 10, 2026)

## Naming Moved on November 23

In this chapter's addendum of November 23, this book wrote: "Naming has not moved either."<br/>
On November 13, 2026, the Treasury Secretary had said that the authority to decide whether to place Megaspeed on the Entity List rests with the Department of Commerce.

Ten days later, on November 23, BIS issued a final rule adding seven parties to the Entity List.<br/>
The rule took effect the same day and was published in the Federal Register on November 25 (91 FR 76148-76150; Docket 261123-0006; RIN 0694-AK59).<br/>
The seven parties added are as follows.

| Destination under which the rule lists them | Party |
| --- | --- |
| Malaysia | MSFusion Sdn. Bhd. / PT Megaspeed International / Speedmatrix Sdn Bhd. |
| Singapore | Apex Enterprise Solutions (Singapore) Private Limited / Megaspeed International Pte. Ltd. / Swiftdata Pte. Ltd. |
| Thailand | Megaspeed (Thailand) Co., Ltd. |

In transactions involving these seven parties, a license is required for all items subject to the Export Administration Regulations. Review is under a presumption of denial.<br/>
As its reason, the rule writes only one sentence: that these parties present a significant risk of being or becoming involved in diverting advanced computing items to unauthorized end uses or end users.<br/>
Neither China nor NVIDIA appears in the text of the rule. Apart from aliases and addresses, ownership is not described either.<br/>
Press reports describe Apex as a company linked to China's Alibaba Group. This book cannot confirm that ownership from the text of the rule.

This chapter wrote that the line around covered parties is drawn in two ways: by the location of headquarters and parent companies, and by naming.<br/>
Naming has now reached companies headquartered outside the D:5 group countries.<br/>
**Companies that stood outside the line of location were brought inside the line by name.**

The next day, November 24, Malaysia's Ministry of Investment, Trade and Industry announced that it would tell every data-center operator in the country not to host these seven parties and not to provide them with space or services.<br/>
In the same announcement, the ministry stated that, of the three parties the rule lists under Malaysia, PT Megaspeed International is, according to the records of the Malaysian Investment Development Authority, not an entity in Malaysia, nor a data-center operator or tenant in the country.<br/>
Malaysia has been reported to require, since July 2025, its own permit for exporting or transshipping U.S.-made high-performance AI chips.

This chapter read that Singapore wrote it does not enforce export controls imposed unilaterally by other countries.<br/>
Malaysia, in response to the U.S. naming, issued guidance to its own data-center operators.<br/>
**Faced with the same U.S. terms, two third countries wrote different ways of receiving them.**

## The Number Licensed and the Number Shipped

In the addendum of November 1, this chapter read from NVIDIA's own disclosure that H200 shipments were only a small fraction of the licensed amount and less than 1% of Data Center revenue in the most recent quarter.

On November 19, 2026, Chairman Mast of the U.S. House Foreign Affairs Committee used his authority under the Export Control Reform Act to release license application information on NVIDIA's and AMD's AI chips for China.<br/>
According to the committee, from December 2025 through May 2026, applications covered 3.4 million chips for China, and BIS approved more than 879,000.<br/>
It has been reported that it is not clear how many of the approvals resulted in actual shipments to China.

In December 2026, NVIDIA filed its quarterly report (Form 10-Q) for the quarter ended October 25, 2026. The company's own statements are as follows.

* Data Center Hopper products revenue to China during the quarter was $2.4 billion. The H200 is a Hopper-generation product.
* In November 2026, it announced that it is no longer shipping H200s into the China market.
* At present, it is not pursuing licenses to ship a successor to the H200 into the China market.

The report does not give a reason for stopping shipments.

This chapter wrote that, on top of the amount the United States wrote "may be shipped," China layered a condition of "not letting them buy."<br/>
In the following quarter, $2.4 billion in revenue was recorded. Then, in November, it was the selling side that announced it would stop shipping.<br/>
The side that granted the licenses, the side that restricted sales, the side that sells. **The party that announced the halt was not the side that wrote the instruments.**<br/>
This book does not judge why the selling side made that decision. The report does not say.

## China Stated Its Opposition on November 17

Regarding the data-center rule (see this chapter's addendum of November 23), a spokesperson for China's Ministry of Commerce answered as follows on November 17.

> 美方做法背离两国元首达成的重要共识，破坏市场规则和国际经贸秩序，冲击全球半导体产业链供应链稳定。中方对此强烈不满，坚决反对。<br/>
> (The U.S. approach deviates from the important consensus reached by the two heads of state, undermines market rules and the international economic and trade order, and disrupts the stability of global semiconductor industrial and supply chains. China is strongly dissatisfied with this and firmly opposes it.)

The same answer states that if the United States insists on going its own way, China will take countermeasures.<br/>
As of December 9, 2026, this book has not confirmed any announcement setting out Chinese countermeasures against this rule.

(Added on December 23, 2026)

## Forty-Seven Parties Were Brought Inside the Line by Name

On December 18, 2026, a BIS final rule adding 47 parties to the Entity List took effect.<br/>
It was published in the Federal Register on December 22 (91 FR 84485; FR Doc 2026-26009; RIN 0694-AK61).<br/>
Seven had been added on November 23. In less than a month, nearly seven times that number followed.

Four of the 47 were added for reasons unrelated to AI semiconductors: dealings with Pakistani military programs, and the transshipment of aircraft parts to Russia.<br/>
The other 43 concern advanced semiconductors and servers.<br/>
Because some companies are listed under two destinations, these make 46 entries. They break down as follows.

| Destination under which the rule lists them | Entries (advanced semiconductors and servers) |
| --- | --- |
| Singapore | 13 |
| Taiwan | 12 |
| Malaysia | 9 |
| **Japan** | **3** |
| China | 3 |
| Indonesia | 2 |
| Brazil / France / South Korea / Thailand | 1 each |

**Only three of the 46 entries are under China.**<br/>
The list exists to keep chips from reaching China, yet almost every name on it is a company outside China.<br/>
Three of them are listed under Japan.

Of the three parties under Japan and ten of those under Taiwan, the rule writes that they are involved in diverting advanced semiconductors and servers to unauthorized end users.<br/>
For another 22 entries, it also cites dilatory, evasive, or misleading behavior during end-use checks.<br/>
For every party, a license is required for all items subject to the Export Administration Regulations, and review is under a presumption of denial.<br/>
These are determinations by the U.S. government. This book does not judge whether they are correct.

## The List Was Rewritten

The same rule revises three entries made in November. One of them is PT Megaspeed International.

In the addendum of December 10, this chapter read a point made by Malaysia's Ministry of Investment, Trade and Industry: that PT Megaspeed International, which the United States had listed under Malaysia, was not an entity in Malaysia.<br/>
The rule of December 18 changed that entry to "Megaspeed International Sdn. Bhd." Sdn. Bhd. is a Malaysian company form.<br/>
And it newly added "Pt Megaspeed International Indonesia" under Indonesia.

The rule does not state why it made the change.<br/>
What can be confirmed is this: **an entry that a third country said was wrong was rewritten 25 days after it was made.**<br/>
Naming is a powerful tool. Write one name, and dealings with that company stop in principle. That is exactly why its effect depends on whether the name is right.

## Singapore Began Examining the Company Under Its Own Companies Act

On December 21, 2026, Singapore's Ministry of Finance announced that it had appointed an inspector to investigate Megaspeed and three other companies. The appointment was made on December 20, under Singapore's Companies Act.<br/>
The police and customs are investigating breaches of domestic law, such as false declarations. To complement that work, the inspector will look more broadly at the companies' business, finances, and management.<br/>
One of the three other companies, Aurica Pte. Ltd., also appears in the U.S. rule of December 18.

As reasons, the ministry cites further allegations that emerged through the news and U.S. congressional hearings, and financial statements Megaspeed filed on December 1 that showed a substantial increase in revenue and assets.<br/>
It adds that it does not condone companies using their association with Singapore to circumvent or violate the laws of other countries, including export controls.

In the addendum of November 23, this chapter read Singapore's statement that it does not enforce export controls imposed unilaterally by other countries.<br/>
Nothing in the new announcement says that Singapore will enforce the U.S. rules. What it is using is its own Companies Act.<br/>
**It does not enforce another country's terms. But it examines the same company under its own law.** Singapore is doing both.

In the United States, criminal proceedings had already moved.<br/>
On December 8, 2026, federal prosecutors in the Southern District of New York reportedly charged three men with conspiring to divert servers containing NVIDIA semiconductors to China on behalf of Megaspeed and others.<br/>
An indictment is not a finding of guilt. Megaspeed has reportedly denied wrongdoing repeatedly.

## The Rule's Numbers Are About to Become Statute

On December 21, 2026, the U.S. House of Representatives passed the Export Controls Modernization Act of 2026 (S. 6088) by a vote of 331 to 0.<br/>
The Senate had passed it by unanimous consent the day before, December 20.<br/>
What remains is the President's decision. As of December 22, 2026, the President had neither signed nor vetoed it. **It is not yet law.**

The text of the bill contains the very numbers this chapter has been reading.

| Item | Until now: Commerce Department rules | The bill, S. 6088 |
| --- | --- | --- |
| Line on capability | Case-by-case review if TPP is under 21,000 and DRAM bandwidth is under 6,500 GB/s | If either figure is met or exceeded, **all licenses denied** to parties located in a "country of concern" such as China |
| Line on quantity | Aggregate TPP to China and Macau at no more than 50% of that shipped for U.S. end use | Aggregate shipments to China and Macau at no more than 50% of those shipped for U.S. end use |
| Remote use | License required for data centers above 12,000,000 aggregate TPP | Final regulations requiring a license within 60 days of enactment; threshold set by Commerce |
| Before a license is approved | No advance notice to Congress in the rules this book has read | Copy of the application and proposed license to congressional committees at least **15 days** before approval |
| Power to change the numbers | Commerce can change them by amending its rule | **No change for 18 months** after enactment; after that, submission to Congress at least 30 days in advance |

**The line has barely moved. What changes is who draws it.**

The January rule was written by the Department of Commerce. A line Commerce wrote is a line Commerce can move.<br/>
If the bill becomes law, the same line will have been written by Congress. Commerce will be unable to move it for the time being, and will have to show Congress each license before approving it.<br/>
This chapter wrote that the standard is public while the authority to apply it is reserved.<br/>
The bill is Congress reaching for the authority the executive had reserved for itself.

There are differences, too.<br/>
The January rule wrote the quantity ceiling in aggregate TPP. The bill writes "aggregate shipments." It does not say they are to be added up by performance.<br/>
The definition of "country of concern" names Hong Kong alongside Macau.<br/>
The maximum civil penalty rises from the greater of $300,000 or twice the value of the transaction to the greater of $1.2 million or four times the value. The period for pursuing violations becomes ten years.<br/>
A mechanism to verify that exported chips have not been diverted becomes mandatory within one year of enactment. What NVIDIA announced on November 30 it would begin on its own (see the December 10 addendum to Chapter 7), the law would require of every company.

## If Allies Do Not Write It, the United States Will

Section 3 of the bill concerns the equipment used to make semiconductors.<br/>
In the Prologue, this book wrote that it does not cover national shares of semiconductor manufacturing equipment, because primary sources could not be reached. That policy does not change. What is read here is not shares but an instrument.

Section 3 calls on allies to impose the same controls on equipment for which there is no substitute.<br/>
All deep ultraviolet (DUV) immersion lithography machines are included.

```mermaid
graph TD
    A["Within 90 days of enactment<br/>──────<br/>List the equipment<br/>with no substitute"] --> B["Negotiate with allies<br/>──────<br/>Ask them to impose<br/>the same controls"]
    B --> C{"Within 150 days<br/>──────<br/>Has the ally<br/>written controls?"}
    C -->|"Yes"| D["Leave it to<br/>that country's controls"]
    C -->|"No"| E["Extend U.S. controls<br/>to that country's equipment"]

    style A fill:#161A2A,stroke:#3C3B6E,color:#E4E6F0
    style B fill:#161A2A,stroke:#3C3B6E,color:#E4E6F0
    style C fill:#1F1F23,stroke:#4A4A52,color:#E8E6E1
    style D fill:#1F1F23,stroke:#4A4A52,color:#E8E6E1
    style E fill:#FFFFFF,stroke:#8A8A90,stroke-width:2px,color:#0A0B0D
```

The 150-day deadline can be extended once, by up to 90 days. The section expires after five years.<br/>
Press reports name ASML of the Netherlands and Tokyo Electron of Japan among the companies affected.

Singapore and Malaysia each wrote for themselves how they would receive the U.S. terms.<br/>
For allies that make the equipment, Section 3 narrows the room for that choice.<br/>
**Write it yourself, or have the United States write it for you.** The competition to write the terms is spreading beyond the two countries.

## Within Six Days, Two Answers Came From the United States

On December 15, 2026, President Trump and President Xi Jinping met in Miami.<br/>
The record published by the Chinese side reads as follows.

> 特朗普表示美国愿向中国出口更多芯片。双方同意在芯片领域开展合作，实现互利共赢。<br/>
> (Trump said that the United States is willing to export more chips to China. The two sides agreed to cooperate in the field of chips for mutual benefit.)

This is the Chinese side's record. This book has not confirmed a U.S. announcement stating the same.<br/>
Six days later, the U.S. Congress passed a bill prohibiting exports of the most advanced semiconductors to China.

The next day, December 22, a spokesperson for China's Ministry of Commerce sharply criticized the bill.<br/>
The spokesperson described its purpose as forcing other countries to align with unilateral U.S. controls, and said that China will take countermeasures if the United States insists on going its own way.<br/>
As of December 22, 2026, this book has not confirmed any announcement setting out such countermeasures.

**When we say "the United States is writing the terms," that United States is not one actor.** The President, the Department of Commerce, and Congress are each giving a different answer.

(Corrected on December 28, 2026)

Three points in this chapter's addendum of December 23 are revised.

* The statement that Congress "passed a bill prohibiting exports of the most advanced semiconductors to China" was too broad. What the bill bars from licensing are semiconductors at or above a set level of performance (see the table in "The Rule's Numbers Are About to Become Statute"). Those below the line remain eligible for a license, subject to conditions such as notice to Congress.
* The statement that an entry "was rewritten 25 days after it was made" counts from November 23, the day PT Megaspeed International was placed on the list.
* On the December 8 indictment, this book had not reached the Department of Justice release. According to the release, two of the three defendants had already been charged in March 2026. The one newly added in December was a single defendant.

(Added on December 28, 2026)

## The President Wrote That He Would Let the Bill Through Unsigned

S. 6088 was reportedly sent to the President on December 21, 2026.<br/>
In the week that followed, his answer changed twice.

| Date (U.S. time) | President Trump's answer |
| --- | --- |
| December 22 | Asked whether he would sign, he said, in effect, wait and see |
| December 24 | Told NBC News that he would sign |
| December 27 | Wrote on social media that he would not sign, but would allow the bill to move forward |

The post of December 27 also gives reasons. The bill is not necessary, it says, and does serious damage to the relationship with China.<br/>
It also says that a very large purchase of farm products China had been preparing is now lost. This is the President's claim. This book has not confirmed any document in which the Chinese side announced the same.

A bill can become law without a signature.<br/>
If the President neither signs nor vetoes it within ten days of receiving it, not counting Sundays, the bill becomes law as it stands, so long as Congress is in session. The deadline is reported to be January 1, 2027.<br/>
**As of December 27, 2026, it is not yet law.**

This book compared the final text sent to the President with the Senate-passed version read in the addendum of December 23. The provisions were the same.<br/>
The figures and deadlines in the table of that addendum therefore apply to the final version as they stand.

If the bill becomes law, the Department of Commerce must submit a list of semiconductor manufacturing equipment with no substitute to congressional committees within 90 days of enactment.<br/>
**Terms the President called "not necessary" would be carried out by that same President's Department of Commerce.**<br/>
This chapter wrote that when we say "the United States is writing the terms," that United States is not one actor. In the post of December 27, the President himself put that in writing.

## The Allies Objected. None Said It Would Write the Controls Itself

Section 3 of the bill presses allies that make the equipment to write their own controls or have the United States write them.<br/>
Three answers came right after Congress passed it.

| Country or region | Date | Position made public |
| --- | --- | --- |
| EU (European Commission) | December 21 | Regrets the adoption. Export controls that reach beyond a country's borders are not an appropriate approach between close partners. Will continue to oppose any implementation that harms the EU and its member states |
| Netherlands | December 21 | Unnecessary and unwise. There is no justification for forcing allies to revise their export controls. Will keep opposing implementation together with its European partners |
| Japan | December 22 | Concerned that it may undermine the premise that countries cooperate on export controls under their own sovereignty. Declines to comment on the effect on Japanese companies, as the bill is not yet law |

All three rest on the premise that a country decides its own export controls.<br/>
And none of them said it would write the same controls as the United States.<br/>
**If the bill becomes law, the 150-day clock starts with the objections still standing.**

Japan has one more question awaiting an answer: the three companies on the Entity List.<br/>
At a press conference on December 22, Minister of Economy, Trade and Industry Akazawa said that Japan is asking the U.S. government for the reasons behind the listings, and asking the listed companies whether they did anything that may have been the reason. One of the three had been approved for a subsidy from his ministry.

## Orders From a Company That Could Not Pass Screening Were Placed Under Other Names

The Department of Justice release of December 8 describes in concrete terms, based on the indictment, how servers are alleged to have moved.<br/>
The three defendants are accused of conspiring to divert servers containing NVIDIA GPUs to China.

```mermaid
graph TD
    A["Megaspeed<br/>──────<br/>Cannot pass the screening<br/>of a U.S. server maker"] --> B["Orders under other names<br/>──────<br/>A Japanese company and<br/>a Southeast Asian company<br/>are used"]
    B --> C["Getting past inspections<br/>──────<br/>Non-working replica servers<br/>are put on display"]
    C --> D["The real servers<br/>go to China"]

    style A fill:#161A2A,stroke:#3C3B6E,color:#E4E6F0
    style B fill:#1F1F23,stroke:#4A4A52,color:#E8E6E1
    style C fill:#1F1F23,stroke:#4A4A52,color:#E8E6E1
    style D fill:#FFFFFF,stroke:#8A8A90,stroke-width:2px,color:#0A0B0D
```

The diagram combines the methods the indictment alleges into one flow. The replicas are alleged in the part of the case concerning the two defendants charged earlier.<br/>
According to the release, one defendant asked a broker to use a Japanese company to order more than 1,000 servers. The release does not name that company. Whether it is one of the three Japanese parties on the Entity List cannot be read from the release.

The department does not name the manufacturer either. Press reports identify it as Super Micro Computer.<br/>
On December 24, The New York Times reported that the company's board had been warned as early as 2024 that sales might violate export controls. The company says it found no evidence that any current member of senior management knew of the diversion.<br/>
Neither that company nor Megaspeed has been charged in this case. An indictment is not a finding of guilt. The three defendants are presumed innocent until proven guilty.

This chapter wrote that writing one name stops dealings with that company in principle.<br/>
What the indictment describes is the other side of that. **Stop one name, and another name is used.**

## Singapore Turns to Its Law on the Proceeds of Crime

On December 24, 2026, it was reported from court records that prosecutors in Singapore plan to charge Megaspeed on December 28. It will be the first time the company faces criminal charges there.<br/>
The law to be used provides for, among other things, confiscating the benefits of crime. There are two charges: moving the benefits of one's own crime, and moving the benefits of another's crime while knowing, or having reason to know, what they are.<br/>
Which crime the benefits came from, and how much is involved, has not been reported. Megaspeed has denied wrongdoing.

The addendum of December 23 read the appointment of an inspector under the Companies Act. This time it is a criminal law.<br/>
Neither is an export control law.<br/>
**Without enforcing the U.S. terms, Singapore is closing in on the same company under its own law.** That stance has not changed.

## China's Answer Is Still Only Advance Notice

China has answered the bill with one strong statement after another.

* On December 23, Reuters reported that China was considering broad restrictions on rare earth exports in retaliation. An outright ban, and an extension of controls to foreign-made chipmaking equipment containing Chinese rare earths, are reportedly among the options. Reuters said it could not determine whether any decision had been made.
* On December 25, China's Ministry of Commerce said that China will resolutely take countermeasures. If the bill is implemented and supply chains are thrown into disorder, it said, the United States will bear full responsibility.
* On December 27, the ministry said it had completed two trade barrier investigations into the United States and reached its conclusions. They examined whether the United States is disrupting global supply chains and whether it is impeding trade in green products. The conclusions will be published at an appropriate time.

The trade barrier investigations were opened in March in response to U.S. investigations of China. China has not said that they are countermeasures against this bill.<br/>
**As of December 27, 2026, this book has not confirmed any announcement setting out countermeasures against the bill.** What will be stopped, from when, and how far? That has not yet become a document.

## What Is Happening on the Countable Side

What the instrument delimits is compute performance and memory bandwidth.<br/>
The scale of the reality to which that instrument applies is worth confirming.

By Stanford HAI's tally, the power capacity of AI data centers reached **roughly 29.6GW as of Q4 2025.**<br/>
Given that New York State's peak demand is about 31GW, the compute infrastructure for AI alone consumes power comparable to an entire state.

In the number of data centers, the asymmetry is starker still.<br/>
As of 2025: **United States 5,427, Germany 529, United Kingdom 523, China 449.** The United States exceeds second place by more than tenfold.<br/>
This figure counts facilities, however, and does not reflect differences in facility scale, compute capacity, or utilization.

That what is being counted is once again not fully settled is exactly as seen in Chapter 1.<br/>
But the instrument read in this chapter is not a question of counting.<br/>
TPP 21,000, DRAM bandwidth 6,500 GB/s, 50% of domestic shipment — these are figures written in a document, with no room for interpretation.

And this instrument has more to say.<br/>
The object of the controls was not the chip alone.

### References

1. Bureau of Industry and Security, U.S. Department of Commerce, "Revision to License Review Policy for Advanced Computing Commodities," Federal Register Vol.91 No.10, pp.1684-1689 (FR Doc 2026-00789 / Docket 260112-0028 / RIN 0694-AK43 / effective January 15, 2026)<br/>
   <https://www.govinfo.gov/content/pkg/FR-2026-01-15/html/2026-00789.htm>
2. Stanford University Human-Centered Artificial Intelligence (HAI), "2026 AI Index Report, Chapter 1: Research and Development" (AI data-center power capacity 29.6GW; country breakdown of data-center counts, compiled from Cloudscene for counts and the IEA for power)<br/>
   <https://hai.stanford.edu/ai-index/2026-ai-index-report/research-and-development>

(Added on November 1, 2026)

3. NVIDIA Corporation, "Form 10-Q, for the quarterly period ended July 26, 2026" (filed August 26, 2026; H200 licenses for China, restriction by the PRC government, $0.4 billion charge, less than 1% of Data Center revenue, inspection in the United States and 25% import tariff)<br/>
   <https://www.sec.gov/Archives/edgar/data/1045810/000104581026000075/>

(Added on November 23, 2026)

4. U.S. Department of Commerce / U.S. Department of Justice, "Joint Statement from Department of Commerce and Department of Justice on Megaspeed Investigation" (November 16, 2026; the investigation having attracted significant public attention in the past week; investigation opened in 2024, records request in May 2025, NVIDIA's "no sell" list and the on-site end-use check in June 2025, criminal investigation led by the Department of Justice)<br/>
   <https://www.commerce.gov/sites/default/files/2026-11/DOC-DOJ-Joint-Statement.pdf>
5. Ministry of Home Affairs, Singapore, "Singapore's Investigations into Alice Huang (Huang Le) and Megaspeed International Pte Ltd" (November 12, 2026; incorporation in Singapore; Alice Huang as a Hong Kong resident and then-CEO, Chairperson, and one of the key controllers; investigation opened in February 2025, suspected false declarations, conclusion of February 2026, not investigated for espionage, Singapore does not enforce unilateral export controls imposed by other countries)<br/>
   <https://www.mha.gov.sg/media-room/newsroom/singapore-investigations-into-alice-huang-huang-le-and-megaspeed-international-pte-ltd/>
6. Bureau of Industry and Security, U.S. Department of Commerce, "One Year Suspension of Expansion of End-User Controls for Affiliates of Certain Listed Entities," Federal Register Vol.90 No.216, pp.50857-50858 (FR Doc 2025-19846; published November 12, 2025; suspends the interim final rule of September 30, 2025, 90 FR 47201, from November 10, 2025 to November 9, 2026)<br/>
   <https://www.govinfo.gov/content/pkg/FR-2025-11-12/html/2025-19846.htm>
7. The White House, "Fact Sheet: President Donald J. Trump Strikes Deal on Economic and Trade Relations with China" (November 1, 2025; one-year suspension of the interim final rule on affiliates; China's suspension of the export controls announced on October 9, 2025)<br/>
   <https://www.whitehouse.gov/fact-sheets/2025/11/fact-sheet-president-donald-j-trump-strikes-deal-on-economic-and-trade-relations-with-china/>
8. Bureau of Industry and Security, U.S. Department of Commerce, "Extension of the Suspension of Expansion of End-User Controls for Affiliates of Certain Listed Entities," Federal Register Vol.91 No.215, pp.70789-70790 (FR Doc 2026-22793 / RIN 0694-AK34; published and effective November 9, 2026; suspension extended to January 10, 2027)<br/>
   <https://www.govinfo.gov/content/pkg/FR-2026-11-09/html/2026-22793.htm>
9. Bureau of Industry and Security, U.S. Department of Commerce, "Addressing Remote Access to Advanced Semiconductors," Federal Register Vol.91 No.222, pp.74970-74999 (FR Doc 2026-23529 / Docket 261116-0005 / RIN 0694-AK50; published and effective November 19, 2026; §744.24, the preamble's explanation of §744.23, license requirements for five countries, amended §742.6(b)(10)(iii)(A)(2), rescission of the AI Diffusion Rule)<br/>
   <https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23529.htm>
10. Kyodo News, "対中密輸で『巨大闇市場』形成　エヌビディア半導体、英紙報道" (Smuggling to China forms a "huge black market" for NVIDIA semiconductors, UK paper reports; November 23, 2026; relays a Financial Times report; press report)<br/>
   <https://news.jp/i/1497339610790068616>
11. Reuters, "Bessent says Treasury favored limits on Megaspeed" (November 13, 2026; remarks on CNBC; press report)<br/>
   <https://www.yahoo.com/news/politics/articles/bessent-says-treasury-favored-limits-141721285.html>

(Added on December 10, 2026)

12. Bureau of Industry and Security, U.S. Department of Commerce, "Additions to the Entity List," Federal Register Vol.91 No.226, pp.76148-76150 (FR Doc 2026-23999 / Docket 261123-0006 / RIN 0694-AK59; effective November 23, 2026, published November 25; seven parties in Malaysia, Singapore, and Thailand; presumption of denial; reason for the additions)<br/>
   <https://www.govinfo.gov/content/pkg/FR-2026-11-25/html/2026-23999.htm>
13. The Star, "Two Malaysian entities added to US BIS entity list - Miti" (November 24, 2026; announcement by Malaysia's Ministry of Investment, Trade and Industry; guidance to data-center operators; the ministry's statement on PT Megaspeed International; press report)<br/>
   <https://www.thestar.com.my/business/2026/11/24/two-malaysian-entities-added-to-us-bis-entity-list---miti>
14. iThome, "美國將Megaspeed等7家東南亞公司列入實體清單" (November 24, 2026; Malaysia requiring a permit since July 2025 for exporting, re-exporting, or transshipping U.S.-made high-performance AI chips; press report)<br/>
   <https://www.ithome.com.tw/news/180794>
15. House Foreign Affairs Committee, "Chairman Brian Mast Exercises Legislative Authority to Publicly Release AI Chip License Information for China" (November 19, 2026; 3.4 million chips requested for China, more than 879,000 approved)<br/>
   <https://foreignaffairs.house.gov/news/press-releases/chairman-brian-mast-exercises-legislative-authority-to-publicly-release-ai-chip-license-information-for-china>
16. Reuters (published by the Taipei Times), "House describes Nvidia sales approved to China" (November 21, 2026; unclear how many approvals resulted in actual shipments; press report)<br/>
   <https://www.taipeitimes.com/News/biz/archives/2026/11/21/2003868105>
17. NVIDIA Corporation, "Form 10-Q, for the quarterly period ended October 25, 2026" (filed December 2026; Data Center Hopper products revenue to China of $2.4 billion; announcement in November 2026 that H200 shipments to China had stopped; not pursuing licenses for a successor)<br/>
   <https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000101/nvda-20261025.htm>
18. Ministry of Commerce of the People's Republic of China, "商务部新闻发言人就美商务部发布限制远程获取先进半导体相关措施答记者问" (November 17, 2026)<br/>
   <https://www.mofcom.gov.cn/syxwfb/art/2026/art_3a69f2058b724dd39cd8ecddcaa4ab87.html>

(Added on December 23, 2026)

19. Bureau of Industry and Security, U.S. Department of Commerce, "Additions and Revisions to the Entity List," 91 FR 84485 (FR Doc 2026-26009 / RIN 0694-AK61; effective December 18, 2026, published December 22; addition of 47 parties and the reasons; revision of three entries including PT Megaspeed International; counts by destination tabulated by this book from the rule's list)<br/>
   <https://www.federalregister.gov/documents/2026/12/22/2026-26009/additions-and-revisions-to-the-entity-list>
20. Ministry of Finance, Singapore, "Appointment of Inspector to Investigate Megaspeed International Pte. Ltd. and 3 Other Companies" (December 21, 2026)<br/>
   <https://www.mof.gov.sg/news-resources/newsroom/appointment-of-inspector-to-investigate-megaspeed-international-pte--ltd--and-3-other-companies/>
21. ABC News, "3 charged with allegedly diverting Nvidia chips to China for Megaspeed in elaborate scheme" (December 8, 2026; press report; the Department of Justice release itself was not reached)<br/>
   <https://abcnews.com/US/3-charged-federal-prosecutors-allegedly-diverting-nvidia-tech/story?id=138757715>
22. NBC News, "Singapore launches new probe into Megaspeed, company at center of Nvidia scandal" (December 20, 2026; Megaspeed's denial of wrongdoing; press report)<br/>
   <https://www.nbcnews.com/business/corporations/singapore-launches-new-probe-megaspeed-company-center-nvidia-scandal-rcna615727>
23. U.S. Congress, "S. 6088, Export Controls Modernization Act of 2026," Engrossed in Senate (passed the Senate December 20, 2026; Sections 2 to 6)<br/>
   <https://www.govinfo.gov/content/pkg/BILLS-119s6088es/html/BILLS-119s6088es.htm>
24. House Foreign Affairs Committee, "Chairman Mast Applauds House Passage of the Export Controls Modernization Act of 2026" (December 21, 2026; passed the House 331-0)<br/>
   <https://foreignaffairs.house.gov/news/press-releases/chairman-mast-applauds-house-passage-of-the-export-controls-modernization-act-of-2026>
25. NBC News, "New export controls put global AI chip industry on edge, rattling markets" (December 22, 2026; the President not having indicated whether he will sign; effect on ASML; press report)<br/>
   <https://www.nbcnews.com/business/markets/export-controls-nvidia-asml-trump-stocks-rcna615947>
26. Tom's Hardware, "Congress unanimously passes three-bill China AI chip crackdown" (December 2026; effect on Tokyo Electron; press report)<br/>
   <https://www.tomshardware.com/tech-industry/artificial-intelligence/congress-unanimously-passes-three-bill-china-ai-chip-crackdown-package-targets-asml-chipmaking-tools-adds-smuggling-safeguards-and-curbs-trumps-license-power>
27. Embassy of the People's Republic of China in the United States of America, "习近平出席美国总统特朗普举行的晚宴" (posted December 16, 2026; record of the December 15 meeting)<br/>
   <https://us.china-embassy.gov.cn/zgyw/202612/t20261216_12080788.htm>
28. Xinhua (published by People's Daily Online), "商务部回应美2026年出口管制现代化法案" (December 22, 2026)<br/>
   <https://finance.people.com.cn/n1/2026/1222/c1004-40855875.html>

(Added on December 28, 2026)

29. U.S. Congress, "S. 6088, Export Controls Modernization Act of 2026," Enrolled Bill (final version sent to the President; comparison with the Senate-passed version by this book; no differences in the provisions)<br/>
   <https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/html/BILLS-119s6088enr.htm>
30. Trump's Truth (archive of President Trump's social media posts), "Donald J. Trump, December 27, 2026, 4:26 PM" (that he will not sign and why; that he will allow the bill to move forward)<br/>
   <https://www.trumpstruth.org/statuses/44092>
31. CNBC, "Trump says he will let export-control bill become law without his signature" (December 27, 2026; what happens if the President neither signs nor vetoes; press report)<br/>
   <https://www.cnbc.com/2026/12/27/trump-chip-export-control-bill.html>
32. Reuters (published by the Taipei Times), "China vows to counter US chip curbs" (December 26, 2026; the December 24 statement that he would sign; press report)<br/>
   <https://www.taipeitimes.com/News/biz/archives/2026/12/26/2003870095>
33. CASRAI, "US-China truce extended; 50% export rule pending" (December 23, 2026; the bill reaching the President on December 21, the January 1 deadline, and the President's December 22 remark; article relaying Reuters)<br/>
   <https://casrai.org/news/us-china-truce-july-2027-bis-affiliates-rule>
34. European Commission, "Statement by the Commission on the adoption by the US Congress of the MATCH Act" (December 21, 2026; the MATCH Act is the name of the bill on which Section 3 of S. 6088 is based)<br/>
   <https://ec.europa.eu/commission/presscorner/detail/en/statement_26_2902>
35. Government of the Netherlands, "Verklaring van Nederland over de aanname van de MATCH Act" (December 21, 2026; republication of the government statement)<br/>
   <https://www.opennieuwsbank.nl/rijksoverheid/2026/12/21/verklaring-van-nederland-over-de-aanname-van-de-match-act>
36. Ministry of Economy, Trade and Industry, Japan, "赤澤経済産業大臣の閣議後記者会見の概要" (Summary of Minister Akazawa's press conference; December 22, 2026; concern over the bill; the three Japanese companies on the Entity List)<br/>
   <https://www.meti.go.jp/speeches/kaiken/2026/20261222001.html>
37. U.S. Department of Justice, "Three Defendants Charged in Superseding Indictment with Conspiring to Divert U.S. Technology to China" (December 8, 2026)<br/>
   <https://www.justice.gov/opa/pr/three-defendants-charged-superseding-indictment-conspiring-divert-us-technology-china>
38. The Next Web, "Super Micro's board was warned over chip exports in 2024, NYT reports" (December 24, 2026; article relaying The New York Times and the company's explanation; press report)<br/>
   <https://thenextweb.com/news/super-micro-board-export-warnings-2024-nyt>
39. The Next Web, "Megaspeed faces its first criminal charges as Singapore sets a court date" (December 24, 2026; article relaying reports by Singapore broadcaster CNA and others based on court records; press report)<br/>
   <https://thenextweb.com/news/singapore-megaspeed-criminal-charges-proceeds-nvidia>
40. Reuters (published by The Edge Malaysia), "China weighs broader rare earth export curbs in showdown over US chip bill" (December 23, 2026; press report)<br/>
   <https://theedgemalaysia.com/node/830829>
41. Ministry of Commerce of the People's Republic of China, "商务部新闻发言人就美拟签署《2026年出口管制现代化法案》答记者问" (December 25, 2026)<br/>
   <https://www.mofcom.gov.cn/syxwfb/art/2026/art_9c02d085f8f9496fbd75a9a66b6f3790.html>
42. Ministry of Commerce of the People's Republic of China, "商务部新闻发言人就对美两起贸易壁垒调查有关情况答记者问" (December 27, 2026)<br/>
   <https://www.mofcom.gov.cn/syxwfb/art/2026/art_fbaaf51cf0b84caa83dee6e48b2c063b.html>

<br/>

---

# Chapter 4: Regulation Overtook the Chip and Reached the Model

The rule read in the previous chapter contains provisions separate from the performance ceiling.<br/>
Those two provisions are presented first, without interpretation.

## Provision (vii)(2) ── Model Weights Shall Not Be Transferred

This is the content of (dd)(1)(vii)(2).

An IaaS (Infrastructure as a Service) provider **shall not transfer model weights trained on the AI commodity in question to an end user not disclosed on the license.**<br/>
It cannot be done without BIS approval.

The provision leaves no room for interpretation.<br/>
What is controlled is not the transfer of the chip.<br/>
It is the transfer of **what was trained on that chip.**

## Provision (vii)(3) ── Access to Trained Algorithms Shall Not Be Provided Either

The following provision, (dd)(1)(vii)(3), goes further.

**Remote access to algorithms trained** on the AI commodity in question **shall not be provided, directly or indirectly**, to any party falling under (dd)(1)(iv).

The declaration covers the eight countries seen in the previous chapter.<br/>
Belarus, China, Cuba, Iran, Macau, North Korea, Russia, Venezuela.<br/>
Companies headquartered or parented in these are included as well.

## The Object of Control Moved From the Thing to What the Thing Produced

What did these two provisions change?

Export control is by origin an institution that binds the crossing of borders by things.<br/>
What may be carried where. To whom it may be sold.<br/>
Its object was always a thing that physically moves.

But what (vii)(2) and (vii)(3) bind is not a thing.<br/>
It is **weights, which are data**, and **access, which is a state.**<br/>
The chip stays in a data center inside the United States and does not move an inch.<br/>
What moves is only the set of numbers that chip produced, and the right to touch them.

**Regulation overtook the chip and reached what the chip produced.**

Place these two provisions alongside the instruments of the previous chapter and the structure resolves.

```mermaid
graph TD
    A["Physical layer<br/>TPP 21,000<br/>DRAM 6,500"] --> B["Supply volume<br/>no more than 50%<br/>of domestic shipment"]
    B --> C["Measurement<br/>third-party lab<br/>qualification revocable"]
    C --> D["Product<br/>model weights<br/>transfer prohibited"]
    D --> E["Connection<br/>remote access<br/>prohibited"]
    E --> F{"Not the thing,<br/>but what the thing produced"}

    style A fill:#161A2A,stroke:#3C3B6E,color:#E4E6F0
    style B fill:#161A2A,stroke:#3C3B6E,color:#E4E6F0
    style C fill:#161A2A,stroke:#3C3B6E,color:#E4E6F0
    style D fill:#1F1F23,stroke:#8F2D33,color:#F0E6E4
    style E fill:#1F1F23,stroke:#8F2D33,color:#F0E6E4
    style F fill:#FFFFFF,stroke:#8A8A90,stroke-width:2px,color:#0A0B0D
```

The upper three layers bind things and quantities.<br/>
In the lower two, the object of binding itself changes.

## The Layer Regulation Reached Is Closing on Its Own

Consider here a movement separate from regulation.

By Stanford HAI's tally, of the **102 notable models announced in 2025, the largest group — 47 — were provided by API access only.**<br/>
API-only release has risen consistently since 2020.

On training code, the picture is clearer still.<br/>
**Of the 102, 81 keep their training code closed.**<br/>
Only **four** were released as open source.

As of 2020, open and closed stood at roughly equal numbers.<br/>
In five years, that ratio inverted.

And it is not only one camp that is closing.<br/>
The source states it by name.<br/>
Resource-intensive models including those of OpenAI, Anthropic, and Google **disclose none of the following: training code, parameter counts, dataset size, or training duration.**

Regulation prohibited "the transfer of weights" and "access to trained algorithms."<br/>
In the same period, on the market side, weights, training code, and parameter counts have simply stopped being published at all.

## The Two Movements Point the Same Way

Causation cannot be asserted here.<br/>
Whether regulation drove the closing, whether the closing came first and regulation caught up, or whether the two proceed independently — this book does not hold the data required to decide.

What can be confirmed is only the fact that **the directions coincide.**<br/>
On the side of instruments, the transfer of products and the provision of connection were prohibited.<br/>
On the side of the market, publication of those products itself declined.<br/>
Reachability is narrowing from both law and commercial practice.

This structure has been described from another angle as well.<br/>
*Frontier-Grade Open Weights*, by the same author as this book, treats the problem from a different direction.<br/>
Open-weight models reached frontier-grade performance.<br/>
But not everyone can reach them.<br/>
Holding 2.8 trillion parameters of weights, running them across 64 or more accelerators, verifying them independently — the actors capable of that are few.<br/>
**It is published, yet unreachable.**<br/>
**That book names this condition "Privileged Open."**<br/>
**And it argues that what moved was not ownership of the model but the location of scarcity.**

What that book treated were the constraints imposed by physics and by markets.<br/>
What this chapter has read is **the same unreachability, written by a state as an instrument.**

> 📘 **The Frontier Was Opened. But It Was Never Made Open.**<br/>
> Have frontier-grade open-weight models actually been opened?<br/>
> <https://github.com/Leading-AI-IO/frontier-grade-open-weights>

(Added on November 1, 2026)

## China, Too, Has Begun Writing Terms on AI Technology Exports

On October 16, 2026, China's Ministry of Commerce and Ministry of Science and Technology published "商务部 科技部公告2026年第48号" (MOFCOM-MOST Announcement No. 48 of 2026).<br/>
It is a call for comments on a draft revision of the 《中国禁止出口限制出口技术目录》 (Catalogue of Technologies Prohibited and Restricted from Export).<br/>
It covers **40 technologies in three fields — artificial intelligence, biomedicine, and photovoltaics — of which 23 are artificial intelligence.**<br/>
Comments are accepted until November 15.<br/>
Until the catalogue is formally revised and implemented, exporting the covered technologies requires **registration** on the Ministry of Commerce platform, effective from the date of the announcement.

The same announcement contains one more sentence.

> 对已通过开源、发表学术论文等方式进入公共领域的技术，不纳入管理范围。<br/>
> (Technologies that have already entered the public domain through open source, publication of academic papers, or similar means are not included in the scope of control.)

The U.S. clauses read in this chapter prohibited the transfer of trained model weights and the provision of access to trained algorithms.<br/>
China's draft writes terms on the export of AI technology while **placing what has been made public outside the scope of control.**

This book does not compare the two on a single scale, because their definitions of "technology" differ.<br/>
The specific criteria for the 23 AI items have been reported, but since this book has not reached the text of the draft revision, it does not record them.<br/>
What can be confirmed goes only this far: **the United States is no longer the only side writing terms on the products of AI.**

(Added on November 23, 2026)

## The Provision Binding Weights as an Item Disappeared; the Provision Binding Connection Expanded

The BIS rule that took effect on November 19, 2026 (see the addendum to Chapter 3) made two changes bearing on this chapter's subject as well.

The first is a deletion.<br/>
**ECCN 4E091**, which designated model weights as an item subject to export controls, was removed from the Commerce Control List. An ECCN is a classification number on that list.<br/>
Along with it, the foreign direct product rule for model weights (§734.9(l)) was also removed. This is a provision that extends U.S. export controls to items made outside the United States, if they were made using U.S. technology or similar inputs.<br/>
Both were provisions introduced by the AI Diffusion Rule of January 2025. The AI Diffusion Rule required licenses for exports of advanced semiconductors and model weights under tiers set by country, and its intended rescission had been announced in May of that year (see Objection 2 in the Final Chapter). The same rule formally rescinds the AI Diffusion Rule itself.<br/>
As its reason, BIS writes that it judged license requirements based on destination or end use to be more effective.

The second is an expansion.<br/>
A provision drawing a line by the quantity of compute a data center provides to companies in China and elsewhere was newly created (§744.24).

The two clauses this chapter read — the prohibition on transferring weights and the prohibition on providing remote access to trained algorithms — sit in (dd) of the January 15 rule.<br/>
(dd) is the paragraph specifying the information that applicants for case-by-case review for China and Macau must submit.<br/>
The list of amendments in the November 19 rule does not include any change to (dd). The amended text also continues to require the submission of information under (dd).

To summarize:<br/>
**The provision binding weights as an "item" disappeared. The provision binding "who may touch" compute expanded.**

This chapter wrote that the object of control moved from the thing to what the thing produced.<br/>
Beyond that point, the November rule places its center of gravity less on counting weights as a product and more on asking who uses the compute.<br/>
The clause prohibiting the transfer of products remains as a condition of case-by-case review.<br/>
This book does not judge which will become the main instrument going forward. It records the two provisions side by side.

(Added on December 10, 2026)

## China's Draft Revision Is Still a Draft

In the addendum of November 1, this chapter read that China's Ministry of Commerce and Ministry of Science and Technology published a draft revision adding 23 AI technology items to the catalog of technologies prohibited or restricted from export.<br/>
The comment period closed on November 15, 2026.<br/>
As of December 9, 2026, this book has not confirmed any announcement formally revising the catalog.<br/>
Pre-export registration under the announcement remains required until the formal revision takes effect.

On the U.S. side, the provision binding weights as an item disappeared in November (see the previous section).<br/>
On the Chinese side, the revision adding AI technologies to the catalog remains a draft.<br/>
**On both sides, the terms written on what models produce have not yet fully settled.**

(Added on December 23, 2026)

## Capability Can Be Copied Without Taking the Weights

This chapter read that regulation overtook the chip and reached the weights the chip produced.<br/>
S. 6088, the bill that cleared the U.S. Congress on December 21, 2026 (see the addendum to Chapter 3), tries to draw a line one step further on.

An AI model's capability can be copied without stealing its weights.<br/>
Ask it a great many questions, collect the answers, and use them as teaching material for another model. This method is called distillation.<br/>
Section 6 of the bill defines doing this without authorization and at industrial scale, against an AI model whose internals are not public, as a "model extraction attack."<br/>
It covers cases such as circumventing access restrictions or using fraudulent accounts. A breach of the terms of service alone does not qualify. Ordinary research and evaluation are also excluded.

The bill requires the government to do the following.

* Within 90 days of enactment, assess who in countries such as China has carried out model extraction attacks.
* Maintain and publish a list naming the attackers and **the AI models derived from those attacks**.
* Within 210 days, determine whether each attacker should be added to the Entity List.
* The President may impose sanctions on providers of fraudulent accounts that facilitate the attacks.

As this chapter confirmed, of the 102 notable models of 2025, the largest group, 47, can be used only through an API.<br/>
Their weights were never outside to begin with. The only thing outside is their answers.<br/>
**The bill draws a line on how those answers may be collected.** The object regulation pursues has moved from the chip to the weights, to the connection, and now to the exchange of questions and answers.

Meanwhile, a prohibition on transferring weights does not appear among the certifications Section 2 requires before a license is approved.<br/>
What appears is preventing remote access by unauthorized parties, and providing a list of remote end users.<br/>
As in the November rule, the emphasis falls less on counting weights than on asking who is using the compute.

On the Chinese side, as of December 22, 2026, this book still has not confirmed a formal announcement of the revision adding 23 AI technology items to the export catalog.

(Added on December 28, 2026)

## China Drew a Numerical Line on What Walking Robots Can Do

The editions of December 10 and December 23 missed an announcement from China.<br/>
It is Announcement No. 63 of 2026 of the Ministry of Commerce and the General Administration of Customs, dated November 30, 2026. It requires a license to export robots that move on legs, along with their components, software, and technology. It takes effect on December 29, 2026.

| Item | When a license is required |
| --- | --- |
| Legged robots | Any one of seven criteria, including a weight of 80 kg or more with battery, a top speed of 20 km/h or more, or a range of 15 km or more |
| Wheel-legged robots | The same weight line; any one of seven criteria, including a top speed of 25 km/h or more or a range of 25 km or more |
| Joint modules | Peak torque above 200 N·m, and above 100 N·m per kilogram |
| Software | Operating systems, simulation, and **data collection and model training** systems for these robots, among others. No performance line |
| Technology | Ten types, including perception, **deciding what to do**, and coordinating multiple robots. No performance line |

This chapter read that U.S. regulation moved from the chip to what the chip produced.<br/>
This announcement puts both the body that AI moves and the mind that moves it on a single control list.

The United States drew a numerical line on the computing power of semiconductors. China drew a numerical line on the weight and speed of robots.<br/>
**Both write, in numbers, the line beyond which a license is required.**<br/>
This is, however, a licensing system and not a ban. The Ministry of Commerce cited the items' military uses as its reason, and reportedly said that applications meeting the rules will be approved. Motion control technology used for basic research is excluded.

As of December 27, 2026, this book still has not confirmed a formal announcement of the revision adding 23 AI technology items to the export catalog.

## To Which Layer Have the Terms Been Written?

A ceiling was drawn on physical performance, supply volume was bound as a ratio, the measuring party was designated, the transfer of products was prohibited, and even the provision of connection was prohibited.

**From the chip to what the chip produced, the terms are written continuously.**

What, then, of the stage before that — the material from which models are trained?<br/>
The next chapter reads the data institutions of both countries.<br/>
What appears there is not opposition but **a difference in what each institution takes as its object.**

### References

1. Bureau of Industry and Security, U.S. Department of Commerce, "Revision to License Review Policy for Advanced Computing Commodities," Federal Register Vol.91 No.10, pp.1684-1689 ((dd)(1)(vii)(2) / (dd)(1)(vii)(3) / (dd)(1)(iv) / effective January 15, 2026)<br/>
   <https://www.govinfo.gov/content/pkg/FR-2026-01-15/html/2026-00789.htm>
2. Stanford University Human-Centered Artificial Intelligence (HAI), "2026 AI Index Report, Chapter 1: Research and Development" (access types and training-code disclosure for the 102 notable models of 2025)<br/>
   <https://hai.stanford.edu/ai-index/2026-ai-index-report/research-and-development>
3. Satoshi Yamauchi, "Frontier-Grade Open Weights," Leading.AI (2026)<br/>
   <https://github.com/Leading-AI-IO/frontier-grade-open-weights>

(Added on November 1, 2026)

4. Xinhua, "商务部 科技部公告2026年第48号" (October 16, 2026; 40 items — 23 AI, 5 biomedicine, 12 photovoltaics; comments until November 15; interim export registration; exclusion of technologies in the public domain)<br/>
   <https://www.news.cn/20261016/c15d168f570a48838178ca74e12ca9e7/c.html>

(Added on November 23, 2026)

5. Bureau of Industry and Security, U.S. Department of Commerce, "Addressing Remote Access to Advanced Semiconductors," Federal Register Vol.91 No.222, pp.74970-74999 (FR Doc 2026-23529; published and effective November 19, 2026; removal of ECCN 4E091 and §734.9(l), creation of §744.24, rescission of the AI Diffusion Rule)<br/>
   <https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23529.htm>

(Added on December 23, 2026)

6. U.S. Congress, "S. 6088, Export Controls Modernization Act of 2026," Engrossed in Senate (passed the Senate December 20, 2026, and the House December 21; certifications in Section 2; Section 6, "Blocking Large-Scale Adversarial Distillation Efforts")<br/>
   <https://www.govinfo.gov/content/pkg/BILLS-119s6088es/html/BILLS-119s6088es.htm>

(Added on December 28, 2026)

7. Ministry of Commerce and General Administration of Customs of the People's Republic of China, "商务部 海关总署公告2026年第63号 公布对部分腿式机器人相关物项实施出口管制的决定" (published November 30, 2026; effective December 29)<br/>
   <https://www.mofcom.gov.cn/zwgk/zcfb/art/2026/art_15dd5d4a7e144c8ebbe2ce80f446d05f.html>
8. IThome, "商务部、海关总署对部分腿式机器人相关物项实施出口管制，12 月 29 日起实施" (November 30, 2026; explanation by the Ministry of Commerce spokesperson; press report)<br/>
   <https://www.ithome.com/1/034/714.htm>

<br/>

---

# Chapter 5: China Left Ownership Undecided; the United States Has No Institution for Collecting

There is a contrast invoked more often than any other when data is discussed.<br/>
China's state manages data centrally; the United States leaves it to the private sector.

Read the primary documents of both countries and this contrast does not hold.

## China Chose Not to Fix Ownership at All

There is a document published jointly by China's State Council and the Central Committee of the Communist Party of China.<br/>
Its formal title is "Opinions of the CPC Central Committee and the State Council on Building Basic Data Systems to Better Leverage the Role of Data Elements."<br/>
It is commonly called the **"Twenty Data Articles."**<br/>
It was published through Xinhua on December 19, 2022, having passed review at the 26th meeting of the Central Comprehensively Deepening Reforms Commission on June 22 of the same year.

At the center of this document is the **separation of three rights.**<br/>
Rights concerning data are divided into three.

* **The right to hold data resources**
* **The right to process and use data**
* **The right to operate data products**

What deserves attention is that "ownership" is not among the three.<br/>
In its official commentary, the National Development and Reform Commission states the aim of this design as follows.

**"Dilute ownership; emphasize the right of use."**

That is to say: without answering the question of who owns the data, the design **stipulates who may do what at each of three junctures — holding, processing and use, and productization.**<br/>
Disputes over ownership are avoided, and circulation is made to work first.

The same document positions data as **the "fifth factor of production,"** after land, labor, capital, and technology.<br/>
To be a factor of production is to be an object traded in markets.

Summarize this as "centralized state management" and the substance of the design disappears.<br/>
What China institutionalized is **not state ownership of data, but the circulation of use without fixing ownership.**

It has been reported that, under this system, companies became able to carry data resources on their balance sheets.<br/>
China's Ministry of Finance is said to have permitted, in 2023, the recognition of qualifying data resources as intangible assets or inventory.<br/>
However, **the original text from the Ministry of Finance could not be reached**, so this book treats it as a statement resting on reporting and states neither company counts nor amounts.

## The United States Does Have a National Data Strategy

Look at the other side of the contrast.

There is a claim that "the United States has no national data strategy equivalent to China's Twenty Data Articles."<br/>
This is contrary to fact.

The **Federal Data Strategy** exists.<br/>
Its framework was set out in M-19-18 (June 2019) of the Office of Management and Budget (OMB), which prescribes forty practices.<br/>
On that basis a **2020 Action Plan** was published, listing **twenty Actions** as concrete implementation items.

The principal ones include the following.

* **Action 1** — Identify data needs to answer priority questions
* **Action 2** — Establish diverse Data Governance Bodies
* **Action 7** — **Launch the Federal Chief Data Officer Council**
* **Action 8** — **Improve data and model resources for AI research and development**

Data preparation for AI research and development is explicitly included, as Action 8.<br/>
The statement that it "does not exist" cannot stand.

## The Asymmetry Lies Not in Presence but in Object

Are the two countries' institutions the same, then?<br/>
No. But what differs is not whether they exist.

What the Federal Data Strategy takes as its object is **the governance of data held and used by federal agencies.**<br/>
Which department holds which data, how it is managed, published, and shared. The object lies inside government.

What the Twenty Data Articles take as their object is **an institutional foundation for circulating society-wide data as a factor of production.**<br/>
Data held by companies, public data, the rights attaching to them, and the mechanics of trade. The object extends outside government.

**The difference is not the presence of an institution, but the range it reaches.**

This difference, set out in one figure.

```mermaid
graph TD
    A["China: Twenty Data Articles<br/>──────<br/>published December 19, 2022"] --> B["Separation of three rights<br/>──────<br/>right to hold resources<br/>right to process and use<br/>right to operate products"]
    B --> C["Dilute ownership,<br/>emphasize the right of use<br/>──────<br/>National Development and Reform Commission"]
    C --> D["Object: society as a whole<br/>data = the fifth factor of production"]

    E["United States: Federal Data Strategy<br/>──────<br/>OMB M-19-18 / 2020 Action Plan"] --> F["Twenty Actions<br/>──────<br/>Action 2 governance bodies<br/>Action 7 Federal CDO Council<br/>Action 8 AI R&D resources"]
    F --> G["Object: federal agencies<br/>governance of data inside government"]

    D --> H{"The asymmetry<br/>──────<br/>not presence,<br/>but range"}
    G --> H

    style A fill:#2A1416,stroke:#8F2D33,color:#F0E6E4
    style B fill:#2A1416,stroke:#8F2D33,color:#F0E6E4
    style C fill:#2A1416,stroke:#8F2D33,color:#F0E6E4
    style D fill:#1F1F23,stroke:#8F2D33,color:#F0E6E4
    style E fill:#161A2A,stroke:#3C3B6E,color:#E4E6F0
    style F fill:#161A2A,stroke:#3C3B6E,color:#E4E6F0
    style G fill:#1F1F23,stroke:#3C3B6E,color:#E4E6F0
    style H fill:#FFFFFF,stroke:#8A8A90,stroke-width:2px,color:#0A0B0D
```

## The Asymmetry in Where Data Is Born

That the institutions differ in range is a separate question from how much data is actually born.<br/>
In one layer, a clear asymmetry is observed.

By the tally of the International Federation of Robotics (IFR), new installations of industrial robots in 2024 numbered 542,000 worldwide, with an operational stock of 4,664,000.<br/>
Of these, **China installed 295,000** — 54% of the world. Its operational stock reaches 2,027,200.
Japan installed 44,500 and the United States 34,200, each less than one-sixth of China.

Further, the domestic share held by Chinese domestic suppliers has risen **from about 28% to 57%.**<br/>
China is both the side installing and, increasingly, the side supplying.

Industrial robots are frequently cited as a data source for AI that operates in the physical world.<br/>
However, **no independent study comparing the volume or quality of that data across countries could be reached.**<br/>
The asymmetry in unit counts can be confirmed; the grounds for deriving an asymmetry in capability from it are not in this book's hands.

What cannot be derived is not derived.

## The Same Problem of Integration, Solved by Different Actors

Even where the range of institutions differs, the technical problem the two countries face is the same.<br/>
The problem of integrating dispersed data into a form usable for decisions.

There is a case in the United States where this problem was solved as a commercial product.<br/>
*The Palantir Impact*, by the same author as this book, treats the ontology of Palantir Foundry.<br/>
Two of the core principles that book extracts bear directly on this point.

**Integration of nouns and verbs** — <br/>
Not only objects (states) such as customers and parts, but also actions (motions) such as placing orders and changing status, are contained within a single model.<br/>
**Governance of the real world** — <br/>
Against the power to rewrite real operations, control is exercised through branching and review.

The United States realized this as **a commercial product.**<br/>
China, through the separation of three rights in the Twenty Data Articles, is attempting to design it as **a state institution.**

**The same problem, solved by different actors.**

> 📘 **The Palantir Impact: Ontology Strategy Connecting Data and AI**<br/>
> The "ontology" strategy that connects data and AI<br/>
> <https://github.com/Leading-AI-IO/palantir-ontology-strategy>

Institutions close within a country.<br/>
But the competition to write the terms goes beyond borders.<br/>
The next chapter looks at how each country binds other nations to it.<br/>
There, **it cannot be counted at all.**

### References

1. State Council of the People's Republic of China, "Opinions of the CPC Central Committee and the State Council on Building Basic Data Systems to Better Leverage the Role of Data Elements" (published December 19, 2022; passed at the 26th meeting of the Central Comprehensively Deepening Reforms Commission, June 22, 2022)<br/>
   <https://www.gov.cn/zhengce/202212/content_6720768.htm>
2. National Development and Reform Commission, "Interpretation of the Opinions on Building Basic Data Systems to Better Leverage the Role of Data Elements" (separation of three rights; "dilute ownership, emphasize the right of use")<br/>
   <https://www.ndrc.gov.cn/>
3. Federal Data Strategy, "2020 Action Plan," U.S. Federal Government (twenty Actions; Action 7 Federal CDO Council; Action 8 data and model resources for AI R&D)<br/>
   <https://strategy.data.gov/2020/action-plan/>
4. Office of Management and Budget, "M-19-18: Federal Data Strategy — A Framework for Consistency" (June 2019)<br/>
   <https://strategy.data.gov/>
5. International Federation of Robotics, "World Robotics 2025" (2024: 542,000 new installations worldwide / operational stock 4,664,000 / China 295,000, 54%)<br/>
   <https://ifr.org/>
6. Satoshi Yamauchi, "The Palantir Impact: Ontology Strategy Connecting Data and AI," Leading.AI (2026)<br/>
   <https://github.com/Leading-AI-IO/palantir-ontology-strategy>

<br/>

---

# Chapter 6: The Side With a Roster, and the Side Without

"Which camp will you join, the United States or China?" — the question has become a fixture in discussions of AI diplomacy in 2026.<br/>
This chapter shows why the question cannot be answered.

Not for want of information. **Because the institutional forms differ.**

## The U.S. Side Has a Roster

Among the frameworks led by the U.S. Department of State is **Pax Silica.**<br/>
It was launched in December 2025 under Under Secretary for Economic Affairs Jacob Helberg.<br/>
The second summit was held in Washington, D.C. on June 25–26, 2026.

Pax Silica has **24** signatures.<br/>
The breakdown published by the State Department is as follows.

New signatories at the second summit (**10**)<br/>
Argentina / Chile / Costa Rica / El Salvador / the EU / Germany / Greece / Kazakhstan / the Netherlands / Panama

> This figure of 24 requires care as well. Among the ten new signatories stand four entries: the EU, Germany, Greece, and the Netherlands. The EU is a supranational body with 27 member states, and Germany, the Netherlands, and Greece are among them. Three member states signed individually; the remaining 24 did not. Whether the EU's signature extends to those states cannot be determined from the State Department's published text.

There is a roster. But the units listed on it are not uniform.<br/>
The problem of "what is being counted," seen in Chapter 1, has entered even the figure that looks most definite of all — a count of signatures.

Existing signatories (**14**)<br/>
Australia / Finland / India / Israel / Japan / Norway / Qatar / South Korea / Singapore / Sweden / the Philippines / the UAE / the United Kingdom / the United States

Taiwan has expressed support for the principles through a separate joint statement.

(Corrected on November 1, 2026)

The first edition of this book (August 21, 2026) gave the number of signatures as 24.<br/>
But on July 31, 2026 — before the first edition was published — **Italy had become the 25th signatory.** The State Department's release reads, "Italy is the 25th Pax Silica Declaration signatory."

(Added on November 1, 2026)

On October 23, 2026, **Paraguay became the 26th signatory.** Foreign Minister Ramírez signed on behalf of Paraguay at the State Department.<br/>
As of November 1, 2026, the number of signatures is **26.**

The names are published. The count is fixed.<br/>
**It can be treated as a set.**

## And There Is Another Roster

A fact easily confused here should be settled.

Separate from Pax Silica, there exists a document called the **Joint Statement on AI Opportunity.**<br/>
Its signatures number the United States plus 34 countries, **35** in total. The State Department describes this as "close to three dozen."

**Pax Silica's 24 signatures and the AI Opportunity Statement's 35 signatures are different documents and different sets.**<br/>
Conflate the two and both figures lose their meaning.

What the framework actually does is also written in the documents.<br/>
The **Pax Silica Artificial Intelligence Assistance Project** is an initiative directed at Panama.<br/>
It is to develop a platform tracking credentials and provenance across the AI supply chain, integrated with existing customs, port, and transport tracking systems.<br/>
It is to begin with a pilot involving Panama's port and customs authorities.

**The signatures do not stop at declaration; they connect to a system of logistical control.**

(Added on November 1, 2026)

It has been reported that 19 more countries endorsed the AI Opportunity Statement during the UN General Assembly High-Level Week in September 2026, bringing the total to 54.<br/>
The new endorsers include Viet Nam and Georgia.<br/>
These two countries appear by name in a Chinese Ministry of Foreign Affairs release as having signed, on July 31, the founding agreement of the Chinese-side organization described below.<br/>
However, this book has not reached a State Department primary source listing the 19 countries. **It records this as reporting only.**

## The Chinese Side Has No Roster

The framework led by China is the **"Global AI Governance Action Plan."**<br/>
It is a document published by China's Ministry of Foreign Affairs on July 26, 2025.

But this is not an organization holding a roster of member states.<br/>
**It takes the form of an action plan, and a list of member states does not institutionally exist.**

Countries expressing support have been reported. But there is no mechanism by which one signs and one's name is published.<br/>
What constitutes participation. From when. What happens on withdrawal. No mechanism defines these.

(Corrected on November 1, 2026)

The first edition of this chapter wrote that the Chinese-side framework has no roster.<br/>
**This was already inconsistent with the facts on August 21, 2026, when the first edition was published.**

On July 16, 2026, a signing ceremony for the Agreement on the Establishment of the World Artificial Intelligence Cooperation Organization (世界人工智能合作组织) was held in Shanghai.<br/>
According to China's Ministry of Foreign Affairs, **representatives of 29 countries signed the agreement, with these countries becoming founding members of the Organization.**<br/>
The Ministry describes it as "an independent intergovernmental international organization," headquartered in Shanghai.<br/>
Then, on July 30 and 31, eight more countries signed in Beijing: Dominica, Brunei, Togo, Iran, Sudan, Viet Nam, Georgia, and Tanzania (Chinese Ministry of Foreign Affairs).

A mechanism by which participation is fixed by signature and names are recorded had been created on the Chinese side as well.<br/>
The Global AI Governance Action Plan on which the first edition relied is still an action plan without a roster.<br/>
But outside it, **an organization with a roster had been created.** This book overlooked it.

The way the roster is published, however, is not the same as on the U.S. side.<br/>
Of the 29 countries, the Ministry's July 16 release names only five: **Kazakhstan, Laos, Pakistan, Russia, and Indonesia.**<br/>
This book has not reached a Chinese government primary source listing all 29.<br/>
Foreign Minister Wang Yi was reported to have written in August that 38 countries had become founding members, but this book has not reached that original text either.

## Which Is Why the Question Has No Answer

From all of the above, one consequence follows.

**The question "how many countries participate in both the U.S. and Chinese camps" has no institutional answer.**

Set A has a roster. Set B does not.<br/>
An intersection with a set that has no roster cannot be computed.<br/>
It is not that the inquiry was insufficient. On one side, no boundary has been drawn in the first place.

Only one case can be confirmed in primary sources.<br/>
**Kazakhstan** appears by name on the State Department's published list as a Pax Silica signatory — a participant from Central Asia.<br/>
There are reports that it is also engaged with the Chinese framework, but **so long as the Chinese side has no roster, that cannot be established from primary sources.**

(Corrected on November 1, 2026)

This conclusion, too, is revised.<br/>
Since both sides have rosters, the overlap can be counted, at least in part.<br/>
**Kazakhstan** appears by name on the State Department's published list as a Pax Silica signatory (the second summit, June 2026), and in the Chinese Ministry of Foreign Affairs' release as a signatory of the World Artificial Intelligence Cooperation Organization (July 16, 2026).<br/>
Its dual participation, which the first edition said "cannot be established from primary sources," **has now been established from primary sources on both sides.**

On the other hand, the total size of the overlap still cannot be computed.<br/>
The names of all 29 countries on the Chinese side have not been published in primary sources.<br/>
**From a question with no answer, to a question with only part of its answer published.** What has changed is the shape of the question.

```mermaid
graph TD
    A["Pax Silica<br/>──────<br/>24 signatures<br/>names are published"] --> C{"Can the intersection<br/>be computed?"}
    B["Global AI Governance Action Plan<br/>──────<br/>the form of an action plan<br/>no roster of member states exists institutionally"] --> C
    C --> D["Answer: it cannot<br/>──────<br/>on one side, no boundary<br/>has been drawn"]
    A --> E["Case confirmable in primary sources<br/>──────<br/>Kazakhstan, one country"]

    style A fill:#161A2A,stroke:#3C3B6E,color:#E4E6F0
    style B fill:#2A1416,stroke:#8F2D33,color:#F0E6E4
    style C fill:#1F1F23,stroke:#4A4A52,color:#E8E6E1
    style D fill:#FFFFFF,stroke:#8A8A90,stroke-width:2px,color:#0A0B0D
    style E fill:#1F1F23,stroke:#3C3B6E,color:#E4E6F0
```

## What Has Been Reported

On August 14, 2026, Reuters reported on a draft letter from the U.S. State Department.<br/>
It is said to have included a policy under which the 35 signatories of the AI Opportunity Statement would not be permitted dual membership with the Chinese framework.<br/>
The State Department declined to comment on what was described as a leaked internal document, the report states.

This book **records it as reporting only.**<br/>
Since the State Department has not confirmed the content, it is not used in this chapter's conclusion.

(Added on September 16, 2026)

## An Initiative Bearing the Name of a Framework That Has Members

From September 12 to 13, 2026, President Xi Jinping attended the 18th BRICS Summit in New Delhi, India.<br/>
According to the transcript of the Chinese Ministry of Foreign Affairs' regular press conference on September 14, President Xi proposed initiatives there, including an "open source and inclusive AI initiative."<br/>
He also announced that China will be a pioneer in establishing a "BRICS AI open source community" and will establish a "BRICS digital ecosystem cloud platform."<br/>
China will take over the BRICS chairship next year.

Here, one difference in form arises.<br/>
The Global AI Governance Action Plan was an action plan with no roster of members.<br/>
BRICS is a framework whose members are defined.<br/>
The new initiative bears its name.

However, who may join this community, and whether it is limited to BRICS members, cannot be read from the transcript.<br/>
**This book does not write that a roster has been created here.**<br/>
What can be confirmed goes only as far as this: apart from the action plan without a roster, China presented an AI initiative under the name of a framework whose members are defined.

(Added on December 23, 2026)

## The Organization With a Roster Has Begun Operating

On December 19, 2026, the Council of the World Artificial Intelligence Cooperation Organization held its first plenary meeting in Shanghai.<br/>
According to China's Ministry of Foreign Affairs, the meeting adopted the Council's rules of procedure, the secretariat's regulations, and financial regulations, and appointed Chen Jie, nominated by China, as the first Secretary-General.<br/>
Foreign Minister Wang Yi stated that the organization formally began operating that day.

What existed in July was signatures and a roster. By December, rules, financial regulations, and personnel were in place.<br/>
And commitments addressed to members were presented. The six support measures Wang Yi announced include the following.

* Supporting members in deploying and training their own sovereign AI models.
* Providing financing and assistance for members' AI development.
* Giving members priority in places for AI training programs.

This chapter read holding a roster as a form that draws a boundary.<br/>
**Things to be received have now been placed inside that boundary.** What a country can obtain differs by whether it is on the roster.

That same week, on December 15, President Xi Jinping, speaking at the G20 summit in Miami, invited G20 members to take part in this organization and in a planned joint research center on the governance of emerging technologies.<br/>
The boundary is drawn, and the entrance is held open.

A part that cannot be counted remains.<br/>
The ministry's announcement of December 19 says that about 300 representatives of the founding members attended, but gives neither the number of countries nor their names.<br/>
**This book still has not reached a Chinese government primary source listing all 29 countries that signed in July.**

On the U.S. side, Pax Silica still had 26 signatories in December (as tallied by the United States Studies Centre at the University of Sydney).<br/>
The centre states that Kazakhstan is the only country reported to have joined both. That is the same single country this book confirmed in primary sources in November.<br/>
Under Secretary of State Helberg, who launched Pax Silica, is reported to be stepping down.

(Corrected and added on December 28, 2026)

## Inside the Roster, a Second Roster Had Formed

The addendum of December 23 wrote only that Pax Silica still had 26 signatories.<br/>
That was not enough. **On November 15, 2026, ten Pax Silica participants had signed a separate declaration.** This book had missed it.

It is the San Francisco Declaration on the Secure Foundations of Enduring Prosperity. The State Department has published the ten signatories.

> United States / Australia / India / Israel / Japan / Republic of Korea / Qatar / Singapore / United Arab Emirates / United Kingdom

The declaration defines two things to be protected in AI supply chains: "sensitive technologies," which would confer a military or economic advantage if they reached hostile actors, and "critical infrastructure" such as ports, communications, and energy. It calls protecting them a shared endeavor and resolves to set up working groups.

Out of a roster of 26 came a roster of ten.<br/>
Neither the EU nor any EU member state is on it. Nor is Kazakhstan, which has also signed the Chinese-side organization's agreement.<br/>
This chapter read that things to be received were placed inside the Chinese-side roster.<br/>
**Inside the U.S.-side roster, a finer line had been drawn around the countries that promised to protect things together.**

Pax Silica itself still has 26 signatories on the State Department's list as checked on December 28, 2026.

## That It Cannot Be Counted Is Itself a Structure

Chapter 1 showed that the ranking changes with the method of counting.<br/>
What this chapter has shown is that **it cannot be counted at all.**

The former was a problem of measurement. The latter is a problem of the institution itself.<br/>
One side chose the form of a roster; the other chose the form of an action plan.<br/>
That choice itself expresses each side's diplomatic design.<br/>
A roster buys a clear boundary at the cost of raising the bar to participation.<br/>
Having no roster buys breadth of participation at the cost of an ambiguous boundary.

**The choice of form is itself the strategy.**

(Corrected on November 1, 2026)

"The other chose the form of an action plan," in the paragraph above, was not accurate.<br/>
China holds **both** an action plan without a roster and an organization with one.<br/>
If the choice of form is the strategy, what China chose is **the combined use of a form that widens participation and a form that draws a boundary.**

The descent so far has run through upstream, compute, products, data, and alliances.<br/>
In every layer, someone was writing the terms.

Finally, look at the layer where they cannot be written.

### References

1. U.S. Department of State, "Outcomes of the Second Pax Silica Summit" (24 signatories / June 25–26, 2026 / Pax Silica AI Assistance Project)<br/>
   <https://www.state.gov/>
2. U.S. Department of State, "Joint Statement on AI Opportunity" (United States plus 34 countries = 35 signatures)<br/>
   <https://www.state.gov/ai-opportunity-statement>
3. Ministry of Foreign Affairs of the People's Republic of China, "Global AI Governance Action Plan" (published July 26, 2025)<br/>
   <https://www.fmprc.gov.cn/>
4. Reuters, "U.S. State Department draft letter: signatories to AI framework not to be permitted dual participation with Chinese framework" (August 14, 2026; the State Department declined to comment)

(Added on September 16, 2026)

5. Ministry of Foreign Affairs of the People's Republic of China, "Foreign Ministry Spokesperson Guo Jiakun’s Regular Press Conference on September 14, 2026" (September 14, 2026; BRICS AI open source community, BRICS digital ecosystem cloud platform)<br/>
   <https://www.fmprc.gov.cn/eng/xw/fyrbt/202609/t20260914_12021997.html>

(Corrected and added on November 1, 2026)

6. U.S. Department of State, "U.S. Welcomes Italy Into Pax Silica Initiative" (July 31, 2026; Italy as the 25th signatory)<br/>
   <https://www.state.gov/releases/office-of-the-spokesman/2026/07/us-welcomes-italy-into-pax-silica-initiative/>
7. U.S. Department of State, "United States Welcomes Paraguay as Newest Pax Silica Signatory" (October 23, 2026; Paraguay as the 26th signatory)<br/>
   <https://www.state.gov/releases/office-of-the-spokesman/2026/10/united-states-welcomes-paraguay-as-newest-pax-silica-signatory>
8. Ministry of Foreign Affairs of the People's Republic of China, "Signing Ceremony of the Agreement on the Establishment of the World Artificial Intelligence Cooperation Organization Held in Shanghai" (July 16, 2026; 29 signatories as founding members, headquartered in Shanghai; only five countries named — Kazakhstan, Laos, Pakistan, Russia, Indonesia)<br/>
   <https://www.fmprc.gov.cn/eng/wjbzhd/202607/t20260717_11984747.html>
9. Ministry of Foreign Affairs of the People's Republic of China, "Assistant Foreign Minister Liu Bin Has a Group Meeting with Foreign Representatives Signing the Agreement on the Establishment of the World Artificial Intelligence Cooperation Organization" (July 31, 2026; Dominica on July 30; Brunei, Togo, Iran, Sudan, Viet Nam, Georgia, Tanzania on July 31)<br/>
   <https://www.fmprc.gov.cn/eng/xw/wjbxw/202608/t20260804_11998300.html>
10. China Daily Hong Kong (report on Foreign Minister Wang Yi's article; 38 founding members. Original text not reached)<br/>
   <https://www.chinadailyhk.com/article/637838>
11. Morocco World News, "Morocco joins US-led AI Opportunity partnership amid Washington-Beijing tech rivalry" (October 2026; 19 additional endorsers of the AI Opportunity Statement, 54 in total. State Department primary source not reached)<br/>
   <https://www.moroccoworldnews.com/2026/10/340853/morocco-joins-us-led-ai-opportunity-partnership-amid-washington-beijing-tech-rivalry/>

(Added on December 23, 2026)

12. Ministry of Foreign Affairs of the People's Republic of China, "世界人工智能合作组织理事会全体会议在上海召开" (December 19, 2026; adoption of rules, appointment of the Secretary-General, attendance of about 300)<br/>
   <https://www.mfa.gov.cn/wjbxw_new/202612/t20261219_12082991.shtml>
13. Ministry of Foreign Affairs of the People's Republic of China, "王毅宣布世界人工智能合作组织正式投入实体化运行" (December 19, 2026)<br/>
   <https://www.mfa.gov.cn/wjbzhd/202612/t20261219_12082981.shtml>
14. Ministry of Foreign Affairs of the People's Republic of China, "王毅发布中方支持世界人工智能合作组织发展务实举措" (December 19, 2026; six support measures)<br/>
   <https://www.mfa.gov.cn/wjbzhd/202612/t20261219_12082983.shtml>
15. Xinhua, "外交部介绍世界人工智能合作组织首任秘书长情况" (December 21, 2026; nomination by China)<br/>
   <https://www.news.cn/world/20261221/082aa36bd5b34431ac47fc446c350f31/c.html>
16. Embassy of the People's Republic of China in the Sultanate of Oman, "习近平继续出席二十国集团领导人第二十一次峰会" (posted December 16, 2026; remarks at the G20)<br/>
   <https://om.china-embassy.gov.cn/zgyw/202612/t20261216_12080679.htm>
17. United States Studies Centre, "One year of Pax Silica: Progress, challenges and implications for Australia" (December 2026; 26 signatories; Kazakhstan; tally by a research institution)<br/>
   <https://www.ussc.edu.au/one-year-of-pax-silica-progress-challenges-and-implications-for-australia>
18. IANS, "US Pax Silica architect Jacob Helberg to step down" (December 18, 2026; press report)<br/>
   <https://ianslive.in/us-pax-silica-architect-helberg-to-step-down--20261218093603>

(Corrected and added on December 28, 2026)

19. U.S. Department of State, "The San Francisco Declaration on the Secure Foundations of Enduring Prosperity" (November 15, 2026; full text, ten signatories, five proposed working groups)<br/>
   <https://www.state.gov/releases/office-of-the-spokesman/2026/11/the-san-francisco-declaration-on-the-secure-foundations-of-enduring-prosperity>
20. U.S. Department of State, "Pax Silica" (accessed December 28, 2026; list of 26 signatories)<br/>
   <https://www.state.gov/pax-silica>

<br/>

---

# Chapter 7: What Is Moving Is Neither Resources nor Regulation, but People

Six layers have been descended so far.<br/>
In every one, someone was writing the terms. Quantity, performance, ratio, measuring party, transfer, connection, rights, roster.

In the last layer, that structure breaks down.

## Inflows to the United States Fell by Ninety Percent

Take one figure from Stanford HAI's tally.

**AI researchers and developers moving to the United States are down 89% from 2017.**<br/>
And **down 80% in the past year alone.**

Place the two figures side by side and the shape of the decline appears.<br/>
There is a long-run decline of 89%, and the greater part of it is concentrated in the past year.<br/>
This was not a gradual erosion.

## Look at Net Inflow and the Ranking Inverts

Compare countries by net inflow — arrivals minus departures.

| Country | Net inflow, 2025 |
| --- | --- |
| United States | **+26.0** (peak of 324.6 in 2022) |
| Germany | -2.4 |
| Canada | -7.1 |
| **India** | **-16.9** (largest net outflow) |

The United States remains positive.<br/>
But **from 324.6 in 2022 to 26.0 in 2025**, it has fallen to roughly one-twelfth in three years.

India, at -16.9, is the largest net exporter of talent.<br/>
As seen in Chapter 1, India holds third place worldwide in AI paper share (7.55%) and second worldwide in AI authors and inventors (50,460).<br/>
**It is a country that produces and, at the same time, loses.**

## Here Too, Change the Denominator and the Ranking Changes

The structure confirmed in Chapter 1 recurs in the talent layer.

In absolute numbers, the United States is overwhelming.<br/>
AI authors and inventors: United States 220,520, India 50,460, Germany 48,520.<br/>
The United States holds more than four times second place.

But per 100,000 population, the ranking reverses.<br/>
**Switzerland at 110.45 and Singapore at 109.51** take the lead, with the United States at **64.84** and Germany at 58.10.

It is the same structure seen with patents.<br/>
Count by volume and large states come out on top. Count by density and small states do.<br/>
Both are correct, and which one is adopted changes the answer to "who is strong."

## The Layers That Can Be Written, and the One That Cannot

Here, the structure of the whole book appears.

In the six layers up to the previous chapter, the party writing the terms could be identified.<br/>
It is China's administration that sets the rare-earth production quota.<br/>
It is the U.S. Department of Commerce that sets the TPP ceiling.<br/>
It is China's State Council that divides data rights into three.<br/>
It is the U.S. Department of State that publishes the Pax Silica signatories.

But **which country an AI researcher moves to cannot be decided by an instrument.**

The United States sits at the center of the side writing the terms.<br/>
It writes the performance ceiling for chips, writes the ratio for supply volume, designates the measuring party, prohibits the transfer of model weights, and publishes the roster of its camp.

And in that same United States, inflows have fallen to 89% below 2017, and 80% below the level of a year ago.

```mermaid
graph TD
    A["Layers that can be written"] --> B["Upstream<br/>quota, controlled elements, timing"]
    B --> C["Compute<br/>TPP, bandwidth, ratio, measuring party"]
    C --> D["Products<br/>transfer of weights, provision of connection"]
    D --> E["Data<br/>separation of three rights, administrative governance"]
    E --> F["Alliances<br/>signatures, rosters, control systems"]
    F -.-> G["Layer that cannot be written"]
    G --> H["People<br/>──────<br/>down 89% from 2017<br/>down 80% in the past year<br/>net inflow 324.6 → 26.0"]

    style A fill:#1F1F23,stroke:#4A4A52,color:#E8E6E1
    style B fill:#2A1416,stroke:#8F2D33,color:#F0E6E4
    style C fill:#161A2A,stroke:#3C3B6E,color:#E4E6F0
    style D fill:#161A2A,stroke:#3C3B6E,color:#E4E6F0
    style E fill:#1F1F23,stroke:#8F2D33,color:#F0E6E4
    style F fill:#161A2A,stroke:#3C3B6E,color:#E4E6F0
    style G fill:#1F1F23,stroke:#E8E2D8,color:#E8E6E1
    style H fill:#FFFFFF,stroke:#8A8A90,stroke-width:2px,color:#0A0B0D
```

## The Line Between Company and State Cannot Be Drawn by Technology

There is one more thing that resists being written into instruments.<br/>
The boundary between company and state.

Export control classifies its objects by party.<br/>
As seen in Chapter 3, a presumption of denial is maintained for companies headquartered or parented in a D:5 group country or Macau.<br/>
For that classification to work, **it must be institutionally possible to define which company belongs to which state.**

A master's thesis addressing this problem exists at the University of Oxford.<br/>
Kot, C.H.B. (2025), *Dual-Use Security Dilemma and the U.S.-China AI Technology Race*.<br/>
It was awarded the university's Sara Norton Prize.

Its subject is the distinguishability of dual-use technology.<br/>
Whether a given technology is for military or civilian use, and whether that can be told apart.<br/>
The thesis **does not explain this from the properties of the technology itself.**<br/>
It explains it from the relationship of subordination between state and private enterprise, and the degree of military-civil integration — **from the structure of political economy.**

For the same technology, distinguishability changes when the relationship between company and state differs.<br/>
**No line is drawn on the side of the technology. The line is on the side of institutions.**

This point bears on the premises of the instruments this book has read.<br/>
The classification "a company headquartered in a D:5 group country" functions because parties can be divided by a legal form — the location of a head office.<br/>
But that form does not necessarily coincide with actual relationships of control.

(Added on November 1, 2026)

## Terms Are Written at the Entrance

On September 18, 2026, the White House published an executive order and a proclamation on the H-1B visa program.<br/>
The proclamation renews the **$100,000 fee** requirement for certain H-1B visa applications, a fee first introduced in September 2025.<br/>
According to the fact sheet issued the same day, H-1B registrations for fiscal year 2027 **dropped by almost 40%,** and registrations filed by the largest IT outsourcing firms **were reduced by 92%.**

The United States writes terms in the layer of people, too.<br/>
But they are **terms imposed on those who come in.**<br/>
The decline in inflows seen in this chapter (down 89% from 2017, down 80% in the past year) is a tally through 2025, and this book does not judge any causal link with this fee.<br/>
What instruments can write extends only to the conditions at the entrance. Which country AI researchers choose still lies outside the instruments.

(Added on November 23, 2026)

## Instruments Reached for the Line This Chapter Called Hard to Write

This chapter named two things that instruments cannot write: the movement of people, and the substantive relationship between company and state.<br/>
And it wrote that the legal form of a head office's location does not necessarily match actual relationships of control.

In November 2026, this point surfaced as a real case.

First, the company side.<br/>
Megaspeed is a Singaporean company. The joint statement of the U.S. Departments of Commerce and Justice also calls it that.<br/>
Since 2024, the company has been under U.S. investigation for possible export control violations. In Singapore, too, it is under investigation on suspicion of false declarations (see the addendum to Chapter 3).<br/>
In a letter to the Secretary of Commerce dated October 13, 2025, U.S. Senator Tom Cotton, citing press reports, had asked that the company's ownership and affiliations be investigated.<br/>
This book does not judge who substantively controls the company. Neither investigation has reached a conclusion.

Next, the people side.<br/>
On November 8, 2026, NVIDIA's board of directors announced that it would open an independent investigation following reports that founder and CEO Jensen Huang had been a target of foreign intelligence activity.<br/>
The announcement states that the board has no reason to believe national security or NVIDIA's secrets were compromised, and that it will review all available information.<br/>
On November 11, the board accepted Jensen Huang's resignation as President, CEO, and director, effective immediately. The current report (Form 8-K) filed with the U.S. Securities and Exchange Commission does not state the reason for the resignation.<br/>
On November 17, NVIDIA announced that it would establish a standing National Security and Export Control Oversight Committee of the board.<br/>
On November 19, the California Attorney General announced that he had served NVIDIA with an investigative subpoena. It asks about the possibility that advanced chips or confidential information reached China, and whether the company misled investors and the public.

What has not been established is written separately.

* The Associated Press reports that The New York Times reported U.S. intelligence officials had concluded that Megaspeed's former CEO was gathering information for China. This book has not reached primary sources showing that conclusion.
* The Associated Press reports that China's Ministry of Foreign Affairs Spokesperson Guo Jiakun, at the regular press conference on November 9, 2026, rejected the allegation as groundless.
* Singapore's Ministry of Home Affairs has announced that the former CEO was not investigated on suspicion of espionage.
* Whether NVIDIA's secrets or advanced chips actually reached China: none of the public-agency documents this book has confirmed makes such a finding.

**This book does not judge who was a spy.** The materials needed to judge have not been made public.

That said, what happened on the side of the instruments can be confirmed.<br/>
The rule that took effect on November 19 (see the addendum to Chapter 3) asks for verification of whether a data center's customers are directly or indirectly "owned or controlled" by persons of Macau or a D:5 group country.<br/>
In the preamble, BIS writes that this verification prevents evasion of the new controls through corporate restructurings or spinoffs.<br/>
Instruments reached for the substantive relationship this chapter called hard to write.

The instrument did not, however, define that relationship.<br/>
**It placed the obligation to verify on the seller and the data center.**<br/>
If verification fails, the seller is presumed to have had "knowledge."<br/>
This chapter wrote that the line lies not in technology but in institutions. The November rule moved the work of verifying that line into private transactions.

This book's account of the layer of people does not change.<br/>
What instruments can write extends to the conditions at the entrance and the conditions of transactions.<br/>
Whose target an executive becomes — no instrument can decide that.

(Corrected and added on December 10, 2026)

## Terms Were Written at the Exit, Too

In the addendum of November 1, this chapter wrote: "What instruments can write goes only as far as the conditions at the entrance."<br/>
**That statement already conflicted with the facts at the time.** China had written terms on the exit side.

The Provisions of the State Council on Outbound Investment (《国务院关于对外投资的规定》, State Council Decree No. 837) were signed on May 5, 2026, promulgated on June 1, and took effect on July 1. They are the State Council's provisions governing outbound investment.<br/>
Article 13 prohibits those making outbound investments from doing the following with goods, technologies, services, and related data whose export the state prohibits or restricts.

> 不得以跨境派遣技术人员、组织人员赴其他国家（地区）工作、跨境提供技术指导、安排人员跨境培训等方式向其他国家（地区）转移国家禁止出口的货物、技术、服务及相关数据<br/>
> (They shall not transfer goods, technologies, services, and related data whose export the state prohibits to other countries or regions by means such as dispatching technical personnel across borders, organizing personnel to work in other countries or regions, providing technical guidance across borders, or arranging cross-border training for personnel.)

For items whose export is restricted, it prohibits transferring them by the same means without a license.

In a "China Business Advisory" dated November 30, 2026, the U.S. Department of State, Department of Homeland Security, and Office of the U.S. Trade Representative listed six Chinese State Council decrees, including this one, and warned of the risks they pose to U.S. companies.<br/>
The advisory describes Decree No. 837 as restricting Chinese entities from transferring technology, data, capital, and talent overseas without prior approval.

What Article 13 binds is not the movement of people as such.<br/>
**It writes people into the instrument as a route by which technology travels.**<br/>
The United States wrote a condition, a fee, on people coming in (see this chapter's addendum of November 1).<br/>
China wrote conditions of prohibition and license on people going out carrying technology.

This chapter's conclusion does not change.<br/>
The U.S. and Chinese instruments this book has confirmed do not determine the choice itself of which country an AI researcher goes to.<br/>
What changes is the statement of how far instruments can write. **Terms are written at both the entrance and the exit.**

(Added on December 10, 2026)

## The Executive Who Resigned Returned Twelve Days Later

This chapter's addendum of November 23 went as far as NVIDIA's board accepting Jensen Huang's resignation on November 11.

On November 23, the board unanimously reinstated Jensen Huang as President, CEO, and director.<br/>
The announcement states that, following a series of discussions and meetings with him, the board was satisfied with respect to his candor and ability to lead.<br/>
It goes on to state that, in reaching its decision, the board received input from senior levels of the U.S. government and, based on that input, is confident that his reinstatement poses no national security risk.

In the addendum of November 23, this book wrote that the Form 8-K does not state the reason for the resignation.<br/>
The quarterly report filed in December does state a reason. The board accepted the resignation after considering Mr. Huang's lack of candor with respect to a series of relationships, including one with a former executive of Megaspeed.

According to the same report, the SEC, the Department of Justice, the Department of Commerce, and multiple state authorities are investigating matters including Megaspeed, former and current NVIDIA customers, export control compliance, and the company's disclosures.<br/>
On December 1 and 2, Jensen Huang and the company's general counsel sat for closed-door transcribed interviews before the House Foreign Affairs Committee and the House Select Committee on China.<br/>
On December 3, Jensen Huang testified at a public hearing of the Senate Banking Committee.

The written statement Jensen Huang submitted to the committee says the following.

* He did not believe Megaspeed was diverting chips to China.
* NVIDIA has not sold restricted chips to any customer it believed was diverting or would divert chips to China.
* But he has come to recognize that no company alone can stop smuggling.

Three days earlier, on November 30, NVIDIA announced an expansion of its export control and national security compliance programs.

* It will require non-U.S. neocloud providers (cloud operators that rent out GPUs) to use Fleet Intelligence, a tool that verifies the identity and location of products and can be used for BIS audits.
* It will apply the Department of Commerce's remote access rules (see the addendum to Chapter 3) worldwide.
* It will continue post-shipment verifications at customer sites.
* It will appoint a chief compliance officer overseeing company-wide compliance, including export controls.

The same announcement states that NVIDIA supports congressional legislation giving the remote access rules a statutory basis.

The addendum of November 23 wrote that the November rule placed the duty to verify on sellers and data centers.<br/>
The selling side built that duty into its product. **For non-U.S. neocloud providers, a function that verifies location has become a condition of doing business.**<br/>
And the selling side itself says that one company cannot stop it alone.

This book does not judge who was a spy.<br/>
As of December 9, 2026, none of the investigations listed here has announced a conclusion.

(Corrected and added on December 23, 2026)

## An Instrument That Can Stop People From Leaving Was Already in Force

In the addendum of December 10, this chapter read China's State Council Decree No. 837 and wrote: "What Article 13 binds is not the movement of people as such."<br/>
That holds for Decree No. 837. But **there was another instrument that stops the movement of people itself.** This book had missed it.

The Provisions of the State Council on Exit and Entry Administration (《国务院关于出境入境管理的规定》, State Council Decree No. 841) were signed on July 22, 2026, released on July 31, and **took effect on September 15**. They govern exit from and entry into the country.<br/>
Article 4 contains the following sentence.

> 中国公民违反出口管制、技术进出口管理等规定，可能危害国家产业安全、技术安全的，国务院商务等有关主管部门可以决定不准其出境。<br/>
> (Where a Chinese citizen violates provisions on export control, the administration of technology import and export, or the like, in a way that may endanger the state's industrial or technological security, the competent departments of the State Council, such as the department of commerce, may decide not to permit that person to leave the country.)

Set the two instruments side by side.

| Instrument | What it binds |
| --- | --- |
| Decree No. 837, Article 13 (in force July 1) | Moving **technology** abroad through people |
| Decree No. 841, Article 4 (in force September 15) | The departure of the **person** who violated the provisions |

Three points stand out.<br/>
First, who decides. Not only the immigration authorities but the commerce department, which administers export control, can stop a person from leaving. The office that stops goods also stops people.<br/>
Second, duration. For other violations, the same Article 4 writes a period of six months to three years. The sentence on technological security writes none.<br/>
Third, notice. Article 6 requires the person to be told the reasons in writing, but allows the person **not to be told** where national security or the like may be affected.

This instrument does not name AI researchers. Those who can be stopped are people who have violated the provisions.<br/>
Bloomberg has reported that AI researchers and executives at companies such as Alibaba and DeepSeek are required to obtain approval from the authorities before traveling abroad. Decree No. 841, however, contains no such prior-approval requirement. Reported practice and what the instrument says need to be read separately.

This changes one of this chapter's conclusions.

This chapter wrote that which country an AI researcher moves to cannot be decided by an instrument.<br/>
What can now be said accurately is this.<br/>
**A state can stop people from leaving. It can charge a fee on people coming in. But it cannot write an instrument that makes people come.**

Stopping someone is not the same as being chosen.<br/>
Instruments reach as far as the exit and the entrance. Where a person wants to work remains outside them.

## One of the Investigations Had Already Reached an Indictment

In the addendum of December 10, this chapter wrote: "As of December 9, 2026, none of the investigations listed here has announced a conclusion."<br/>
That was not enough. The day before, December 8, three men had been indicted in the United States on suspicion of diverting servers to China on behalf of Megaspeed and others (see the addendum to Chapter 3).<br/>
An indictment is not a finding of guilt. But that the investigation had moved a step forward should have been recorded.

Since then, the number of those investigating has grown.<br/>
On December 20, the Singapore government appointed an inspector under its Companies Act (see the addendum to Chapter 3).<br/>
New York's attorney general is also reported to be investigating NVIDIA.<br/>
As of December 22, 2026, none of these has produced a finding of guilt or innocence.

This book does not judge who was a spy. That position does not change.

## What the Last Layer Shows

In the competition to write the terms, two things could not be written.

**The movement of people**, and **the substantive relationship between company and state.**<br/>
The former crosses borders freely, however one tries to write it.<br/>
For the latter, the premise required for writing lies not in technology but in institutions, and those institutions differ by country.

And these two are moving the most.

The side writing the terms can control a great deal.<br/>
But **what can be controlled and what decides the outcome are not necessarily the same.**

### References

1. Stanford University Human-Centered Artificial Intelligence (HAI), "2026 AI Index Report, Chapter 1: Research and Development" (inflows to the United States down 89% from 2017 and 80% in the past year; net inflow by country; AI authors and inventors and per-100,000 figures. Talent data compiled from Zeki Data)<br/>
   <https://hai.stanford.edu/ai-index/2026-ai-index-report/research-and-development>
2. Kot, C.H.B., "Dual-Use Security Dilemma and the U.S.-China AI Technology Race," MPhil Thesis, University of Oxford (2025; awarded the Sara Norton Prize)<br/>
   <https://ora.ox.ac.uk/>

(Added on November 1, 2026)

3. The White House, "Fact Sheet: President Donald J. Trump Further Enhances Program Integrity and Interagency Coordination in the H-1B Visa Program" (September 18, 2026; renewal of the $100,000 fee requirement, FY2027 registrations down almost 40%, registrations by the largest IT outsourcing firms down 92%)<br/>
   <https://www.whitehouse.gov/fact-sheets/2026/09/fact-sheet-president-donald-j-trump-further-enhances-program-integrity-and-interagency-coordination-in-the-h-1b-visa-program/>

(Added on November 23, 2026)

4. NVIDIA Corporation, "Statement from NVIDIA Board of Directors" (November 8, 2026; launch of an independent investigation; no reason to believe national security or NVIDIA's secrets were compromised)<br/>
   <https://investor.nvidia.com/news/press-release-details/2026/Statement-from-NVIDIA-Board-of-Directors/>
5. NVIDIA Corporation, "Form 8-K" (report date November 11, 2026, filed November 12; acceptance of Jensen Huang's resignation as President, CEO, and director; appointment of an interim CEO and a board chair)<br/>
   <https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000082/nvda-20261111.htm>
6. NVIDIA Corporation, "NVIDIA Board of Directors Establishes National Security and Export Control Oversight Committee" (November 17, 2026)<br/>
   <https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Board-of-Directors-Establishes-National-Security-and-Export-Control-Oversight-Committee/default.aspx>
7. State of California Department of Justice, "Attorney General Bonta Serves Investigative Subpoena on Nvidia" (November 19, 2026)<br/>
   <https://oag.ca.gov/news/press-releases/attorney-general-bonta-serves-investigative-subpoena-nvidia>
8. U.S. Department of Commerce / U.S. Department of Justice, "Joint Statement from Department of Commerce and Department of Justice on Megaspeed Investigation" (November 16, 2026)<br/>
   <https://www.commerce.gov/sites/default/files/2026-11/DOC-DOJ-Joint-Statement.pdf>
9. Ministry of Home Affairs, Singapore, "Singapore's Investigations into Alice Huang (Huang Le) and Megaspeed International Pte Ltd" (November 12, 2026)<br/>
   <https://www.mha.gov.sg/media-room/newsroom/singapore-investigations-into-alice-huang-huang-le-and-megaspeed-international-pte-ltd/>
10. Senator Tom Cotton, "Letter to Secretary Howard Lutnick" (October 13, 2025; requests an investigation of Megaspeed's ownership and affiliations, based on The New York Times report of October 9, 2025)<br/>
   <https://www.cotton.senate.gov/imo/media/doc/101325lutnickletter.pdf>
11. Associated Press, "What we know and what we don't as Nvidia investigates an alleged spy plot involving its CEO" (November 9, 2026; published by PBS NewsHour; the content of The New York Times report and remarks by China's Ministry of Foreign Affairs Spokesperson Guo Jiakun; press report)<br/>
   <https://www.pbs.org/newshour/world/what-we-know-and-what-we-dont-as-nvidia-investigates-an-alleged-spy-plot-involving-its-ceo>
12. Bureau of Industry and Security, U.S. Department of Commerce, "Addressing Remote Access to Advanced Semiconductors," Federal Register Vol.91 No.222, pp.74970-74999 (FR Doc 2026-23529; published and effective November 19, 2026; the note on verifying ownership or control, and the preamble's statement on corporate restructurings and spinoffs)<br/>
   <https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23529.htm>

(Corrected and added on December 10, 2026)

13. State Council of the People's Republic of China, "国务院关于对外投资的规定" (Decree No. 837; signed May 5, 2026, promulgated June 1, effective July 1; Article 13)<br/>
   <https://www.gov.cn/zhengce/content/202606/content_7070755.htm>
14. U.S. Department of State, "China Business Advisory: Recent China State Council Decrees Represent Heightened Risks for American Businesses Operating in or Doing Business with the People's Republic of China" (November 30, 2026; advisory by the Department of State, Department of Homeland Security, and USTR; description of Decree No. 837)<br/>
   <https://www.state.gov/releases/office-of-the-spokesman/2026/11/china-business-advisory-recent-china-state-council-decrees-represent-heightened-risks-for-american-businesses-operating-in-or-doing-business-with-the-peoples-republic-of-china/>

(Added on December 10, 2026)

15. NVIDIA Corporation, "NVIDIA Board Reinstates Jensen Huang as President, CEO and Board Director" (November 23, 2026)<br/>
   <https://nvidianews.nvidia.com/news/nvidia-board-reinstates-jensen-huang-as-president-ceo-and-board-director>
16. NVIDIA Corporation, "Form 10-Q, for the quarterly period ended October 25, 2026" (filed December 2026; reason for accepting the resignation; government investigations; interviews of December 1 and 2 and the hearing of December 3)<br/>
   <https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000101/nvda-20261025.htm>
17. Jensen Huang, "Statement of Jensen Huang, US Senate Banking Committee" (December 3, 2026; written testimony)<br/>
   <https://www.banking.senate.gov/imo/media/doc/huang_testimony_12-3-26.pdf>
18. NVIDIA Corporation, "NVIDIA Announces Expanded National Security and Export Controls Compliance Programs" (November 30, 2026)<br/>
   <https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Expanded-National-Security-and-Export-Controls-Compliance-Programs/>

(Corrected and added on December 23, 2026)

19. State Council of the People's Republic of China, "国务院关于出境入境管理的规定" (Decree No. 841; signed July 22, 2026, released July 31, effective September 15; Articles 4 and 6)<br/>
   <https://www.gov.cn/zhengce/content/202607/content_7077172.htm>
20. Foreign Policy Journal, "China's New Exit Controls On Tech Talent And Capital Rattle Global Firms And Investors" (September 24, 2026; relaying Bloomberg's report that AI researchers and others must obtain approval before traveling abroad; press report)<br/>
   <https://www.foreignpolicyjournal.com/2026/09/24/chinas-new-exit-controls-on-tech-talent-and-capital-rattle-global-firms-and-investors/>
21. ABC News, "3 charged with allegedly diverting Nvidia chips to China for Megaspeed in elaborate scheme" (December 8, 2026; press report)<br/>
   <https://abcnews.com/US/3-charged-federal-prosecutors-allegedly-diverting-nvidia-tech/story?id=138757715>
22. Ministry of Finance, Singapore, "Appointment of Inspector to Investigate Megaspeed International Pte. Ltd. and 3 Other Companies" (December 21, 2026)<br/>
   <https://www.mof.gov.sg/news-resources/newsroom/appointment-of-inspector-to-investigate-megaspeed-international-pte--ltd--and-3-other-companies/>
23. Yahoo Finance, "NY attorney general probing Nvidia over Jensen Huang, Megaspeed" (December 16, 2026; press report)<br/>
   <https://finance.yahoo.com/markets/stocks/articles/ny-attorney-general-probing-nvidia-181649844.html>

<br/>

---

# Final Chapter: The Side That Writes the Terms

## Seven Layers Saying One Thing

This book has read the AI competition by dividing it into seven layers.<br/>
What was confirmed in each layer, set out on a single sheet.

| Layer | Party writing the terms | Content of the terms | Primary source |
| --- | --- | --- | --- |
| **Indicators** | Compiling institutions | What is counted. What is taken as the denominator | Stanford HAI, "2026 AI Index," Chapter 1 |
| **Upstream** | China's administration | How much may be released (quota of 270,000 tons) / controlled elements / suspension periods / which firms may pass | USGS, "MCS 2026: Rare Earths" |
| **Compute** | U.S. Department of Commerce, BIS | TPP under 21,000 / DRAM bandwidth under 6,500 GB/s / no more than 50% of domestic shipment / designation of the measuring party, revocable at any time | FR Doc 2026-00789 |
| **Products** | U.S. Department of Commerce, BIS | Prohibition on transferring trained model weights / prohibition on providing remote access to trained algorithms | Ibid. (dd)(1)(vii)(2)(3) |
| **Data** | China's State Council / U.S. OMB | Separation of three rights (dilute ownership, emphasize the right of use) / twenty Actions for federal agency data governance | Twenty Data Articles / Federal Data Strategy |
| **Alliances** | U.S. Department of State / China's Ministry of Foreign Affairs | A roster of 24 signatures and a control system / an action plan with no roster | Pax Silica / Global AI Governance Action Plan |
| **People** | **None** | Cannot be written into instruments | Stanford HAI / Kot (2025) |

(Corrected on November 1, 2026)

In the "Alliances" row of the table above, the Chinese-side entry "an action plan with no roster" overlooked the World Artificial Intelligence Cooperation Organization, whose founding agreement was signed on July 16, 2026 (29 founding members, headquartered in Shanghai). As of November 1, 2026, Pax Silica has 26 signatures (see the corrections to Chapter 6).

(Added on November 23, 2026)

The "Compute" row of the table above now also includes the rule that took effect on November 19, 2026 (FR Doc 2026-23529): a license requirement for data centers wherever located (more than 12,000,000 in aggregate TPP), and the naming of five countries (see the addendum to Chapter 3).<br/>
The two clauses in the "Products" row remain. ECCN 4E091, which had been placed as a separate provision, was removed by the same rule (see the addendum to Chapter 4).<br/>
The suspension period in the "Upstream" row was extended to January 10, 2027 (see the addendum to Chapter 2).

(Added on December 10, 2026)

Naming has been added to the "Compute" row of the table above. On November 23, 2026, seven parties including Megaspeed were placed on the Entity List (see the addendum to Chapter 3).<br/>
On the "People" row: China had written an instrument prohibiting the transfer of export-controlled technology by dispatching people in the course of outbound investment (see the correction and addendum to Chapter 7). Because it is not an instrument determining the movement of people as such, the judgment in this row ("None") does not change.<br/>
The phrase "Cannot be written into instruments" in this row should be read as meaning that no instrument determines the choice itself of which country an AI researcher goes to (see the correction to the last sentence of the Final Chapter).

(Corrected and added on December 23, 2026)

The "People" row of the table above is revised.<br/>
The addendum of December 10 left the finding of "None" unchanged, on the ground that no instrument governed the movement of people itself. But since September 15, China had been able to stop the departure of violators who may endanger technological security (see the correction and addendum to Chapter 7).<br/>
The row should now be read as follows.

| Layer | Party writing the terms | Content of the terms |
| --- | --- | --- |
| **People** | The United States at the entrance, China at the exit. **At the destination, none** | A fee on people coming in / a bar on departure for violators. Which country a person chooses cannot be written |

To the "Compute" row, the naming of 47 parties has been added. In addition, S. 6088, a bill that would turn the ceilings on capability and ratio into statute, has cleared Congress (see the addendum to Chapter 3).<br/>
In the "Products" row, the same bill tries to draw a line on copying capability by collecting AI answers in bulk (see the addendum to Chapter 4).<br/>
In the "Alliances" row, the Chinese-side organization that has a roster began operating on December 19 (see the addendum to Chapter 6).

(Added on December 28, 2026)

In the "Upstream" row, an agreement to extend the suspension to July 10, 2027 has been announced. The deadline in the published announcements is still January 10 (see the addendum to Chapter 2).<br/>
In the "Compute" row, the President stated that he would allow S. 6088 to become law without his signature (see the addendum to Chapter 3).<br/>
To the "Products" row, a Chinese announcement is added. From December 29, a license is required to export robots that move on legs, along with their software and technology (see the addendum to Chapter 4).<br/>
To the "Alliances" row, the San Francisco Declaration, signed by ten of the 26 signatories, is added (see the correction and addendum to Chapter 6).

Six layers have a party writing the terms.<br/>
The last one does not.

And comparing the content of the terms, it becomes clear that **both countries are doing the same kind of thing.**<br/>
China decides how much may be released, and decides to whom and when.<br/>
The United States decides what capability may be transferred, decides who measures it, and decides how it may be used after transfer.<br/>
The means differ. The direction is the same.

**Both are writing the terms under which the other must work.**

(Added on September 16, 2026)

## The Calls to Slow Down Were Also Written as Terms

In September 2026, Dario Amodei, CEO of the U.S. AI company Anthropic, published an essay titled "We Must Pace the Frontier," calling on the industry and on governments to slow the pace of frontier AI development.<br/>
The same essay states that how far the pace can be slowed within democracies is constrained by the size of the lead U.S. companies hold over CCP-affiliated projects.<br/>
It then lists not selling powerful AI chips and semiconductor manufacturing equipment to China, among other measures, as essential to pacing.

At the Chinese Ministry of Foreign Affairs' regular press conference on the 14th of the same month, Spokesperson Guo Jiakun, asked about the calls by Amodei and others to slow down, answered as follows.

> AI is a consequential technology for the wellbeing of all humanity. All parties should jointly promote the open and inclusive development of AI for good and for all. Fear-mongering, confrontation and vicious competition will only hamper efforts toward sound global AI governance, which serves no one’s interest.

This answer does not directly mention Amodei by name, nor the content of the essay.<br/>
In a separate exchange at the same press conference, Spokesperson Guo relayed that President Xi had announced China will be a pioneer in establishing a BRICS AI open source community (see the addition to Chapter 6).

Placed side by side, the two show the same shape as this book's proposition.<br/>
The call to slow down that came from a U.S. AI company writes, as a precondition for pacing, what is not to be transferred to China.<br/>
The Chinese Ministry of Foreign Affairs did not answer the call directly, and in a separate exchange at the same press conference, indicated with whom and what it will open.<br/>
**One side writes whom it will not transfer to; the other indicates whom it will open to.**

The calls to slow down appear to have come from outside the seven layers this book has read.<br/>
Yet their content, too, was a statement of the terms under which the other side may work.

### References (added on September 16, 2026)

1. Amodei, D., "We Must Pace the Frontier" (September 2026)<br/>
   <https://darioamodei.com/post/we-must-pace-the-frontier>
2. Ministry of Foreign Affairs of the People's Republic of China, "Foreign Ministry Spokesperson Guo Jiakun’s Regular Press Conference on September 14, 2026" (September 14, 2026)<br/>
   <https://www.fmprc.gov.cn/eng/xw/fyrbt/202609/t20260914_12021997.html>

(Added on November 1, 2026)

## One Dialogue, Two Names

On September 24, 2026, President Xi Jinping held talks with President Trump at the White House.<br/>
The two governments' releases record the same agreement on AI. But the names differ.

The White House fact sheet published on September 25 writes the following.

* The two leaders agreed to use the term "**super intelligence**" rather than "artificial intelligence" to describe the applicable emerging technologies.
* The two countries established the "**U.S.-China Super Intelligence (SI) Dialogue.**" The next exchange will occur by November 2026.
* The two countries agreed to establish a bilateral communication channel for SI incidents.

The list published by China's Ministry of Foreign Affairs on September 26, "中美达成八点成果共识," writes the following.

* The two sides agreed to establish the "**中美人工智能对话**" (China-U.S. Artificial Intelligence Dialogue) to exchange views on the risks and benefits of artificial intelligence. The next dialogue will be held in November this year.
* The two sides agreed to establish a communication channel for artificial intelligence incidents.

On September 29, the United States signed Executive Order 14434, "Inaugurating the Era of Super Intelligence."<br/>
It directs agencies, to the maximum extent permitted by law, to use "Super Intelligence" and "SI" in place of "Artificial Intelligence" and "AI."<br/>
China's releases continue to write "人工智能" (artificial intelligence) after the talks.

The Introduction and Chapter 1 showed the same indicator reversing its ranking depending on how it is counted.<br/>
What is happening here comes before that.<br/>
**The two countries are writing, separately, the very name of what they are competing over.** <br/>
The U.S. release says the two leaders agreed to use the term; the Chinese release does not use it.<br/>
This book does not judge which account accurately represents the content of the agreement.

### References (added on November 1, 2026)

1. The White House, "Fact Sheet: President Donald J. Trump Advances a Fair and Reciprocal Relationship with China While Hosting Historic State Visit" (September 25, 2026)<br/>
   <https://www.whitehouse.gov/fact-sheets/2026/09/fact-sheet-president-donald-j-trump-advances-a-fair-and-reciprocal-relationship-with-china-while-hosting-historic-state-visit/>
2. Ministry of Foreign Affairs of the People's Republic of China, "中美达成八点成果共识" (September 26, 2026)<br/>
   <https://www.mfa.gov.cn/zyxw/202609/t20260926_12031616.shtml>
3. Ministry of Foreign Affairs of the People's Republic of China, "President Xi Jinping Holds Talks with U.S. President Donald J. Trump" (September 25, 2026)<br/>
   <https://www.fmprc.gov.cn/eng/xw/zyxw/202609/t20260925_12031181.html>
4. Executive Order 14434, "Inaugurating the Era of Super Intelligence," Federal Register Vol.91 No.190, pp.63129-63130 (signed September 29, 2026; published October 2)<br/>
   <https://www.govinfo.gov/content/pkg/FR-2026-10-02/html/2026-20321.htm>

(Added on December 10, 2026)

## Two Names Side by Side in One Meeting Record

On November 19, 2026, President Xi Jinping and President Trump met in Shenzhen.<br/>
The record of the meeting published by China's Ministry of Foreign Affairs writes the two leaders' remarks as follows.

* President Xi: 中美应当加强沟通和协调，防范人工智能安全风险，确保人工智能始终处于人类控制之下。<br/>
(China and the United States should strengthen communication and coordination, guard against the safety risks of artificial intelligence, and ensure that artificial intelligence always remains under human control.)
* President Trump: 双方应保持美中关系稳定发展势头，在农产品、能源、超级智能等领域加强合作<br/>
(The two sides should maintain the momentum of stable development in U.S.-China relations and strengthen cooperation in areas such as agricultural products, energy, and super intelligence.)

In September, the two names were split between the two countries' announcements.<br/>
In November, within a single Chinese record, they were written separately for each speaker.<br/>
**In the same record of the same meeting, "人工智能" (artificial intelligence) and "超级智能" (super intelligence) stand side by side.**

The word "对话" (dialogue) does not appear in the same record.<br/>
In September, both countries' announcements said the next dialogue would be held in November (by November, on the U.S. side).<br/>
As of December 9, 2026, this book has not reached any announcement by either government showing that the dialogue was held in November.

## The Conditions for Stopping, Too, Named the Other Side

On December 6, 2026 (U.S. time), Anthropic CEO Dario Amodei said in a post on X that neither Anthropic nor the U.S. AI industry should stop development unilaterally.<br/>
According to Reuters and others, in the same post he wrote that he would support a pause if it were a "truly global, verifiable pause that included China."<br/>
He also said the chance of such a pause being realized is very low.

The September essay wrote, as a precondition for slowing the pace, what not to give China (see this chapter's addendum of September 16).<br/>
The December post wrote, as a precondition for stopping, that China join and that this can be verified.<br/>
**Both slowing down and stopping are written as conditions on what the other side does.**

### References (added on December 10, 2026)

1. Ministry of Foreign Affairs of the People's Republic of China, "习近平会见美国总统特朗普" (November 19, 2026)<br/>
   <https://www.mfa.gov.cn/web/ziliao_674904/zt_674979/dnzt_674981/xjpcxytjhzz/zxxx_159275/202611/t20261119_12062924.shtml>
2. Reuters (published by Euronext), "Anthropic CEO says US should only pause AI development if China does too" (December 7, 2026; content of Amodei's post on X; press report)<br/>
   <https://live.euronext.com/en/financial-news/anthropic-ceo-says-us-should-only-pause-ai-development-if-china-does-too>

(Added on December 23, 2026)

## Both Names Disappeared, and "Chips" Remained

On December 15, 2026, President Xi Jinping and President Trump held their fourth meeting of the year, in Miami.

In September, the two countries gave the same dialogue different names.<br/>
In November, "人工智能" (artificial intelligence) and "超级智能" (super intelligence) stood side by side in a single Chinese record.<br/>
In December, **neither name appears** in the record of the meeting published by the Chinese side. What appears instead is "芯片," chips.<br/>
The record states that President Trump said the United States is willing to export more chips to China, and that the two sides agreed to cooperate in the field of chips (see the addendum to Chapter 3).

What became of the dialogue that was to be held in November?<br/>
On December 13, the Financial Times was reported to have said that the dialogue had stalled over matters including U.S. semiconductor controls.<br/>
As of December 22, 2026, this book still has not reached any announcement by either government showing that the dialogue was held.<br/>
The subject has not vanished from the conversation, however. Xinhua reported that President Xi spoke about the governance of artificial intelligence at the December 15 meeting.

**The difference over the name has not been settled. The conversation went back a step, to what is to be handed over.**<br/>
And six days later, the U.S. Congress passed terms for not handing it over.

### References (added on December 23, 2026)

1. Embassy of the People's Republic of China in the United States of America, "习近平出席美国总统特朗普举行的晚宴" (posted December 16, 2026; record of the December 15 meeting)<br/>
   <https://us.china-embassy.gov.cn/zgyw/202612/t20261216_12080788.htm>
2. Seoul Economic Daily, "U.S.-China AI Talks Stall as Washington Tightens Chip Curbs" (December 14, 2026; relaying the Financial Times; press report)<br/>
   <https://en.sedaily.com/world/2026/12/14/us-china-ai-talks-stall-as-washington-tightens-chip-curbs>
3. Xinhua, "第一观察·瞬间｜一次具有承前启后重要意义的会晤" (December 16, 2026; President Xi's remarks on artificial intelligence)<br/>
   <https://www.news.cn/politics/leaders/20261216/e2766f8833214a2ea59590e2dea3955b/c.html>

(Added on December 28, 2026)

## Two Names Lived Together in One Declaration

The San Francisco Declaration of November 15, 2026 (see the correction and addendum to Chapter 6) uses the term "super intelligence (SI)" in its text.<br/>
A short note is attached to the term. For some participants, it says, "super intelligence" refers to "artificial intelligence."

In September, the United States and China gave the same dialogue different names.<br/>
In November, the United States had not fully aligned the name even with countries on its own side.<br/>
**The difference in names does not lie only between the United States and China.** Not every ally uses the name the United States chose.

As for the U.S.-China dialogue that was to be held in November, NBC News reported on December 23 that it did not appear to have taken place.<br/>
As of December 27, 2026, this book still has not reached any announcement by either government showing that it was held.

### References (added on December 28, 2026)

1. U.S. Department of State, "The San Francisco Declaration on the Secure Foundations of Enduring Prosperity" (November 15, 2026; note 1, attached to "super intelligence")<br/>
   <https://www.state.gov/releases/office-of-the-spokesman/2026/11/the-san-francisco-declaration-on-the-secure-foundations-of-enduring-prosperity>
2. NBC News, "U.S. and China extend trade truce by 6 months in surprise announcement" (December 23, 2026; the November dialogue not appearing to have taken place; press report)<br/>
   <https://www.nbcnews.com/business/economy/us-china-extend-trade-truce-6-months-surprise-announcement-rcna616200>

## Three Anticipated Objections

### Objection 1: This is not competition but interdependence

Advanced AI chips are manufactured almost entirely by TSMC in Taiwan.<br/>
Principal HBM manufacturing is handled by SK hynix and Samsung (South Korea) and Micron (United States).<br/>
Packaging is handled by ASE Group (Taiwan) and Amkor (United States).<br/>
Neither the United States nor China can complete a single chip on its own.

**This objection is correct.**<br/>
And this book's account does not contradict it.<br/>
It is precisely because interdependence exists that writing the terms carries meaning.<br/>
If complete separation were possible, there would be no need to write terms for the other side to work under.<br/>
It is because the other cannot be cut loose that how much to hand over is written into instruments.

The 50% rule read in Chapter 3 is the clearest case.<br/>
A design in which the ceiling for China is linked to domestic supply performance in the United States **cannot function unless both are presumed to sit inside the same supply chain.**

### Objection 2: Instruments may be written, but they are not enforced

In January 2025, the United States introduced the AI Diffusion Rule.<br/>
But on May 12 of the same year, the Department of Commerce announced its intent to rescind it and made clear it would not be enforced.<br/>
It is a case of a written rule disappearing without ever being applied.

**This objection is also correct.** <br/>
That an instrument is written and that it takes effect are different matters.<br/>
The January 15, 2026 rule this book has read may likewise be rescinded in future.

Yet this fact itself lends support to the book's proposition in one respect.<br/>
Writing a rule and rescinding it are both done by the same party.<br/>
**The authority to write and the authority to nullify what was written are held by the same side.** <br/>
That a rule goes unenforced indicates the breadth of discretion held by the side writing the terms.

(Added on November 23, 2026)

The AI Diffusion Rule, described above as having "disappeared without ever being applied," was formally rescinded by the rule that took effect on November 19, 2026.<br/>
For roughly a year and a half after the intent to rescind was announced, the text remained. It was then erased inside another rule.

In November 2026, three examples of a different shape were added to the point that "that an instrument is written and that it takes effect are different matters" (see the addendum to Chapter 3).

* The side that wrote a rule is suspending it: the suspension, and its extension, of the rule extending the line to affiliates.
* Another country does not enforce a written rule as its own law: Singapore's Ministry of Home Affairs has announced as much.
* Transactions suspected of passing outside a written rule are being investigated after the fact: Megaspeed. The investigations have not reached a conclusion.

This book read non-enforcement as a sign of the breadth of discretion held by the side writing the terms.<br/>
The first example fits this reading. It was the writing side that suspended the rule and extended the suspension.<br/>
The second and third examples do not fit. **There are places outside the instruments that the writing side's discretion does not reach.**

This book's proposition rests on identifying the party writing the terms.<br/>
How far the written terms actually take effect, this book has not measured.<br/>
The limit this objection pointed to has become more concrete than it was at the first edition.

(Added on December 10, 2026)

In the addendum of November 23, this book gave as its second example that another country does not enforce written rules as its own law.<br/>
Since then, it has become clear that third countries do not receive them in only one way. Malaysia's Ministry of Investment, Trade and Industry announced that it would tell domestic data-center operators not to host the seven parties the United States named (see the addendum to Chapter 3).<br/>
Naming moved as well. The Entity List placement that the Treasury Secretary said on November 13 was the Department of Commerce's to decide was made ten days later.<br/>
The investigations around Megaspeed, the third example, have not yet announced a conclusion. NVIDIA's quarterly report states that the SEC, the Department of Justice, the Department of Commerce, and multiple state authorities are investigating.

Places that the writing side's discretion does not reach remain.<br/>
But what happens in those places differs from one third country to another.

(Added on December 23, 2026)

In answer to this objection, this book wrote that the same side holds both the authority to write and the authority to nullify what it has written.<br/>
S. 6088, the bill that cleared the U.S. Congress on December 21, calls for a qualification.

If the bill becomes law, the Department of Commerce will be unable to move the performance line for 18 months. Before approving a license for China, it will have to notify Congress at least 15 days in advance.<br/>
Within the same United States, the authority to write and the authority to nullify would be divided between Congress and the executive.<br/>
**Making the terms hard to erase has itself been written as a term.**

The bill, however, is not yet law. As of December 22, 2026, the President had neither signed nor vetoed it.<br/>
The AI Diffusion Rule was written and then disappeared without being enforced. What becomes of this bill will be recorded in the next edition.

(Added on December 28, 2026)

The President has since stated that he will not sign the bill but will allow it to move forward (see the addendum to Chapter 3).<br/>
If it becomes law, the executive will carry it out under a President who opposed it. How far written terms take effect is decided, as this objection points out, by what is done after they are written.

An example of enforcement has been added on the Chinese side as well. China's Ministry of Commerce fined two Japanese-invested companies for exporting gallium without a license (see the addendum to Chapter 2).<br/>
**Some instruments are never enforced. Under others, penalties have actually been imposed.**

### Objection 3: The frame of "a competition to write the terms" is itself unverified

This book is written on the premise that the design of terms shapes the outcome of competition.<br/>
But that premise has not been verified.

**No study quantitatively verifying, at the industry level, a causal path from the volume of data to AI capability could be confirmed in this book's research.** <br/>
The same holds for studies measuring the effect of centralized state management of data on the speed of AI development.<br/>
Three research engines independently reported this gap, and this book's own additional inquiry did not fill it.

It therefore cannot be asserted that "the side that writes the terms wins."<br/>
What this book has shown is **the fact that both countries are committing institutional resources to writing the terms** — not a proof that this determines the outcome.

As Chapter 7 showed, the layer that is moving most has no terms written for it.<br/>
**This objection points precisely at the place this book does not reach.**

## What the Numbers Did Not Say

In the prologue, three numbers were set out.<br/>
74.24%, 51.91%, 14.31. Carried in the same chapter of the same report, measuring the same "patents," and reversing the ranking three times.

This book has not answered that question.<br/>
It has read instruments instead.

* That it is a quota, not output.
* That the ceiling is drawn as a ratio, not a unit count.
* That the qualification of the measuring party can be revoked at any time.
* That regulation overtook the chip and reached the weights.
* A design that circulates the right of use without fixing ownership.
* The form that holds a roster, and the form that does not.

None of these change with the method of counting. They are written in documents.

**The numbers say who is winning. The documents say who decides.** <br/>
And so far as this book has read, **what both countries are committing institutional resources to is the latter.**

## What Remains After Reading

This book was written in August 2026.<br/>
Much of what it states will be updated.<br/>
Rules will be amended, controls suspended, signatories added, statistics rewritten in next year's edition.

(Added on September 16, 2026)

On September 16, 2026, additions reflecting that month's developments were made to Chapter 6 and the Final Chapter.

(Added on November 1, 2026)

On November 1, 2026, additions reflecting developments since August of that year were made to Chapters 2, 3, 4, 6, and 7 and to the Final Chapter.<br/>
At the same time, statements in Chapter 6 and the Final Chapter were corrected.<br/>
The first edition wrote that the Chinese-side framework had no roster. But before the first edition was published, an organization with a roster had already been created.<br/>
**Part of what this book said could not be counted, could be counted.** This book records that miss as an edition.

(Added on November 23, 2026)

On November 23, 2026, additions reflecting that month's developments were made to Chapters 2, 3, 4, and 7 and to the Final Chapter.<br/>
For the judgment withheld in Chapter 2, an announcement has been issued.<br/>
The events surrounding NVIDIA and Megaspeed are ongoing. This book has written in the main text only what could be confirmed in documents of public agencies, and has stated explicitly where an account rests on press reports.<br/>
When the investigations produce results, the next edition will record whether the statements in this edition were right or wrong.

(Added on December 10, 2026)

On December 10, 2026, additions reflecting developments from late November through December 9, 2026 were made to Chapters 3, 4, and 7 and to the Final Chapter.<br/>
At the same time, a statement in Chapter 7 and the last sentence of the Final Chapter were corrected. The addendum of November 1 wrote that what instruments can write goes only as far as the conditions at the entrance. But China had, by then, already written terms on the exit side.<br/>
**Part of what this book said had not been written, had been written.** This book records that miss as an edition.<br/>
As of December 9, 2026, none of the investigations surrounding NVIDIA and Megaspeed has announced a conclusion.

(Added on December 23, 2026)

On December 23, 2026, additions reflecting developments through December 22 were made to Chapters 2, 3, 4, 6, and 7 and to the Final Chapter.<br/>
The statements on the "People" layer in Chapter 7 and the Final Chapter were also corrected.<br/>
This book wrote that no instrument governed the movement of people itself. But since September, China had had in force an instrument that stops violators from leaving. This is the second time that something this book called "unwritten" in the people layer has turned out to be wrong.<br/>
**Those who write the terms had come closer to people than this book had thought.** This book records that miss as an edition.<br/>
Three things will be checked in the next edition: whether S. 6088 becomes law; whether the two suspensions that expire on January 10 are extended; and whether China takes countermeasures.

(Added on December 28, 2026)

On December 28, 2026, additions reflecting developments through December 27 were made to Chapters 1, 2, 3, 4, and 6 and to the Final Chapter. Unless otherwise noted, dates are local to the country concerned.<br/>
Statements in Chapters 3 and 6 were also corrected, and a Chinese announcement this book had missed was added (Chapter 4).

The previous edition named three things to check next. The answers as of December 27 are as follows.

| What to check | Statements and agreements | Documents |
| --- | --- | --- |
| Will S. 6088 become law? | The President stated that he would let it through unsigned | Not yet law. The deadline is reported to be January 1 |
| Will the two suspensions be extended? | An extension to July 10 was agreed | No announcement or Federal Register notice rewriting the deadline has been confirmed |
| Will China take countermeasures? | It says it will resolutely do so | No announcement setting out countermeasures has been confirmed |

**On all three, the words have moved. The documents have not yet.**<br/>
The next edition will check the same three again, once January 1 and January 10 have passed.

But something will not be updated.<br/>
**The disposition to confirm, in documents, who is writing the terms.**

In this domain, numbers travel alone.<br/>
"China holds seventy percent." "The United States relaxed its controls." "Open weights caught the frontier." —<br/>
Each is correct in one aspect, and each changes shape once the footnote is read.<br/>
The conclusion is settled the moment the method of counting is chosen, and that choice never surfaces.

I have no commercial relationship with any government agency, semiconductor company, or AI lab.<br/>
I receive no funding from either side. **That is why I can write this.**

**Follow the numbers, and you can speak of victory and defeat.** <br/>
But without following the documents, you cannot know what changes next.<br/>
And for the layer that is moving most, no one has yet written anything at all.

(Corrected on December 10, 2026)

"No one has yet written anything at all" in the sentence above was too strong.<br/>
Terms are written in the layer of people, too. The United States imposed a fee on people coming in, and China prohibited dispatching people who carry technology (see the correction and addendum to Chapter 7).<br/>
What has not been written is the choice itself of which country an AI researcher goes to.<br/>
**In the layer that is moving most, no one has yet written where people go.**

<br/>
---

## 📝 License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).<br/>
© 2026 Satoshi Yamauchi / [Leading AI](https://www.leading-ai.io/) — Licensed under CC BY 4.0
