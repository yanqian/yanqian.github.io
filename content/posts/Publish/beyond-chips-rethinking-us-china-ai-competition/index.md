---
title: "Beyond Chips: Rethinking U.S.-China AI Competition"
date: "2026-12-06T17:37:53+08:00"
draft: false
translationKey: beyond-chips-rethinking-us-china-ai-competition
tags:
  - ai
  - semiconductors
  - public
  - note
categories:
  - tech


topics:
  - artificial-intelligence
  - technology-and-society


---

*Technological blockades can slow a competitor’s development. But as artificial intelligence continues to redefine the limits of productivity, what is the true source of a nation’s competitiveness?*

## 1. Jensen Huang’s Logic: Sustaining Technological Leadership Through Technological Dependence

In December 2026, amid debate over U.S. chip export controls, NVIDIA CEO Jensen Huang once again laid out his views on U.S.-China technology competition.

In a U.S. House of Representatives interview transcript, he argued that the United States should establish dominance over the global AI infrastructure layer as quickly as possible:

> America should win the AI infrastructure layer across the world as soon as possible.

His position is that the most advanced technology should reach the United States first, while American companies should remain active in global markets to prevent other countries’ AI infrastructure from being captured by competitors.

[U.S. House interview transcript, p. 157 (December 1, 2026)](https://chinaselectcommittee.house.gov/sites/evo-subsites/selectcommitteeontheccp.house.gov/files/evo-media-document/HFAC-SCC-HUANG-TI-TRANSCRIPT_R2.pdf#page=157)

In Huang’s view, if the United States prohibits the sale of advanced chips to China, Chinese companies will be forced to seek alternatives. In effect, this would create a vast protected market for Chinese chipmakers such as Huawei, allowing them to win orders, accumulate expertise, improve their ecosystems, and eventually compete with American companies worldwide.

By contrast, if Chinese companies are allowed to continue using NVIDIA chips with limited performance, they may remain dependent on American hardware and software. Meanwhile, U.S. companies could use the revenue and economies of scale offered by global markets to keep investing in the next generation of technology.

![A simplified account of Jensen Huang’s competitive logic](assets/beyond-chips-rethinking-us-china-ai-competition/01-diagram.en.svg)

Figure 1: A simplified account of Jensen Huang’s competitive logic, not a complete representation of his argument.

From the perspective of conventional business competition, this logic is quite reasonable. A mature technology ecosystem can generate economies of scale, increase users’ switching costs, and steadily reinforce its own market position.

Competition between nations, however, does not entirely follow the rules of commercial competition. This is especially true in a field such as artificial intelligence, where the technology itself can accelerate further research and development. Under these conditions, the conventional logic of ecosystem competition may face new challenges.

If China continues to use relatively less capable NVIDIA chips, is the United States certain to retain its lead in AI?

What if China uses those chips to develop sufficiently powerful AI, then employs that AI to accelerate the development of domestic chips?

More importantly, once technological self-reliance has become a national strategic objective, can commercial dependence still prevent a country from pursuing an independent path?

## 2. Three Potential Problems with Jensen Huang’s Logic

### 2.1 Lower-Performance Chips Do Not Necessarily Mean Less Capable AI

Any strategy that seeks to preserve an AI lead by supplying performance-limited chips must confront one question: Can a gap in chip performance be translated indefinitely into a corresponding gap in AI capability?

The relationship is not a simple linear one.

AI capability depends not only on the computing performance of individual chips, but also on cluster size, algorithmic efficiency, training data, model architecture, and distributed computing capacity.

Computer systems generally increase computing capacity in two ways: Scale-up and Scale-out. Scale-up improves the performance of individual computing nodes; Scale-out increases the number of nodes.

Suppose the United States has 100,000 advanced chips, while China has 500,000 chips that offer only one-quarter of the performance. Taking effective U.S. compute as the baseline and assuming that China’s clusters operate at 80% relative efficiency, the illustrative calculation would be: United States, 100,000 × 1 = 100,000; China, 500,000 × 0.25 × 80% = 100,000. This is merely an arithmetic comparison based on a specified efficiency assumption.

![Hypothetical comparison of total and effective compute](assets/beyond-chips-rethinking-us-china-ai-competition/02-compute-comparison.en.svg)

Figure 2: Increasing the number of chips may offset part of the performance gap between individual chips. The figures illustrate the principle only. They do not represent actual U.S. or Chinese computing capacity, nor do they imply that the two sides could train models of equal capability.

Real-world distributed computing is, of course, far more complicated than simply adding up compute. As clusters grow, communications bandwidth, GPU memory capacity, energy consumption, cooling, and failure rates all become bottlenecks.

Five lower-performance chips cannot necessarily replace one chip that is five times as powerful. In frontier large-model training in particular, some hardware constraints cannot be overcome merely by adding more chips.

Yet not every AI task requires the most advanced hardware. For large numbers of independent inference requests, synthetic-data generation, and scientific workloads that can run in parallel, adding computing nodes remains valuable.

At the same time, algorithmic advances may reduce the computing resources required to achieve the same level of intelligence.

For a profit-seeking company, deploying large numbers of lower-performance chips may not be optimal. But for an economy that treats AI as a national strategy, cost may not be the sole determining factor, provided the additional burden on resources remains manageable.

**Restricting chip performance can raise the cost of developing AI and may slow research, but the performance gap between individual chips alone cannot tell us what level of AI a country may ultimately achieve.**

### 2.2 Advances in AI Can, in Turn, Accelerate Chip Development

Competition in the conventional semiconductor industry has generally followed a relatively clear upstream-downstream relationship: chips provide computing power, and computing power supports the development of software and applications.

Artificial intelligence is changing that relationship.

AI is not merely a user of chips. It is also becoming a tool for developing them. It can assist with chip architecture, placement and routing, hardware verification, compiler development, and operator optimization.

This is no longer merely a theoretical possibility.

In 2024, Google DeepMind introduced AlphaChip, its AI system for chip design. AlphaChip uses reinforcement learning to optimize chip layouts and has been used to design several generations of Google TPUs.

[Google DeepMind — How AlphaChip transformed computer chip design](https://deepmind.google/blog/how-alphachip-transformed-computer-chip-design/)

This suggests that chips and artificial intelligence may form a self-reinforcing feedback loop.

![Potential positive feedback between AI and chip development](assets/beyond-chips-rethinking-us-china-ai-competition/03-diagram.en.svg)

Figure 3: A potential positive feedback loop between artificial intelligence and semiconductor R&D.

Suppose China uses imported chips to develop sufficiently powerful AI. That AI could support not only existing commercial applications, but also R&D in China’s domestic chip industry.

Compute purchased from the United States today could become a production tool for developing products that compete with American products tomorrow.

Artificial intelligence is not omnipotent, of course. Chip design and chip manufacturing are distinct problems. Even if AI substantially improves design efficiency, it cannot directly eliminate bottlenecks in advanced lithography equipment, precision manufacturing, materials science, or high-volume production yields.

But it does not need to solve every problem. If it can shorten parts of the development cycle, reduce the cost of trial and error, and make engineers more productive, it may still alter the pace of technological catch-up.

That makes chip exports more complicated than exports of conventional industrial goods.

**Selling chips does not merely mean selling a product. It may also mean selling the productive capacity needed to create the next generation of technology.**

### 2.3 Ecosystem Lock-In Is a Cost, Not an Impassable Boundary

NVIDIA’s true competitive advantage does not come entirely from its chips. It also rests on the vast software ecosystem built around CUDA.

After years of development, numerous AI frameworks, operator libraries, development tools, and distributed training systems have been optimized for NVIDIA hardware. Companies seeking to migrate to another chip platform must bear substantial costs in software adaptation, performance optimization, and engineering maintenance.

In software engineering, this is a classic form of Vendor Lock-in.

But the essence of Vendor Lock-in is to raise the cost of leaving an ecosystem—not to make departure technically impossible.

![A software abstraction layer connecting different hardware platforms](assets/beyond-chips-rethinking-us-china-ai-competition/04-diagram.en.svg)

Figure 4: Software abstraction can reduce dependence on particular hardware. Each hardware platform still requires its own adaptation and performance optimization.

Companies can reduce their dependence on particular hardware through software abstraction, compiler optimization, and gradual migration. They do not need to abandon the entire CUDA ecosystem overnight. They can begin with selected inference workloads, then progressively expand to training and more complex computing scenarios.

More importantly, companies and nations do not make decisions according to the same logic.

A company may continue using NVIDIA chips because migration costs are too high. A country, however, must also consider supply-chain security, technological sovereignty, and the risk that future supplies may be cut off.

Once those factors enter the calculation, a technological path that makes little commercial sense may become strategically rational.

AI itself may further reduce the cost of porting code, developing operators, and building a software ecosystem.

Migration nevertheless takes time. Even ample funding cannot instantly create a software ecosystem as mature as CUDA. In a fast-moving industry, completing a migration in one year rather than five may produce an entirely different competitive outcome.

Huang’s strategy may therefore slow China’s departure from the CUDA ecosystem and buy American companies more time. But it is unlikely to eliminate China’s underlying incentive to build an independent technology system.

**Ecosystem lock-in can raise the cost of leaving, but it cannot remove the reasons for doing so.**

## 3. Conversely, Can a Chip Embargo Achieve America’s Strategic Goals?

If Huang’s proposal cannot guarantee long-term U.S. leadership, would the opposite strategy—restricting or even prohibiting exports of advanced chips to China—achieve that goal?

The answer is no less complicated.

### 3.1 The Costs of a Technology Blockade Run Both Ways

In a globalized industrial system, one country can rarely impose a technology blockade on another without affecting its own interests.

Restricting China’s access to advanced chips can indeed raise the cost of developing AI. At the same time, however, U.S. chip companies may lose part of their market, revenue, and technical feedback from real-world applications.

Semiconductors are an exceptionally R&D-intensive industry. A large market helps companies spread their development costs, while sustained commercial revenue supports the development of next-generation products.

If export restrictions cause American companies to lose access to the Chinese market, the underlying demand does not simply disappear. It may gradually shift to other suppliers.

That creates opportunities for domestic Chinese chipmakers. They can gain not only additional revenue but also opportunities to identify problems through real-world use, improve their products, and strengthen their software ecosystems.

Of course, losing part of the Chinese market would not necessarily weaken NVIDIA’s research capabilities. If demand elsewhere in the world makes up for the loss, American companies may still sustain substantial R&D investment.

China, meanwhile, could retaliate by leveraging its advantages in rare earths, critical materials, and parts of the manufacturing supply chain.

A technology blockade may therefore cease to be a one-sided increase in a competitor’s development costs and instead become a process in which both sides drive up each other’s costs.

As global supply chains fragment and rival technology ecosystems duplicate the same work, the world as a whole may also bear higher research and production costs.

### 3.2 China’s Strategic Incentive for Domestic R&D Is Already Established

Whether the United States continues to supply chips may no longer determine whether China pursues independent R&D.

China’s semiconductor self-reliance strategy predates the recent U.S. chip export controls. As early as 2014, China had adopted a long-term policy for developing its integrated-circuit industry.

Export controls did not initiate that strategy, but they have further underscored the importance of supply-chain security.

Once a country recognizes that access to a critical technology could be cut off in the future for geopolitical reasons, restoring supplies in the present does not eliminate that risk.

Continuing to supply chips may reduce the urgency of domestic development, but it also gives China more computing resources. Cutting off supplies creates technical obstacles, but may also channel more policy support, capital, and market demand toward domestic R&D.

![Paths toward domestic R&D under two export policies](assets/beyond-chips-rethinking-us-china-ai-competition/05-diagram.en.svg)

Figure 5: Possible paths toward domestic R&D under different export policies. The real-world effects of the two mechanisms need not be the same.

Under either policy environment, China has an incentive to develop a domestic chip industry. What changes are the resources available to it, the challenges it faces, and the speed at which it may progress.

Determination does not guarantee success. Advanced semiconductors require years of accumulated technological expertise, and concentrated investment can also lead to redundant projects and wasted resources.

Whether export restrictions ultimately accelerate or slow China’s development of domestic technology therefore depends on which effect is stronger: the impediment created by the absence of foreign technology or the stimulus created by greater investment in self-reliance.

But if the U.S. policy objective is to eliminate the possibility of independent Chinese development altogether, export controls are unlikely to achieve it.

### 3.3 Why Does the United States Still Restrict Chip Exports?

The key to understanding this question may lie in reconsidering what the U.S. government and NVIDIA are each trying to optimize.

For NVIDIA, China is an important market. Losing it means not only lost revenue but also the possible emergence of a more powerful competitor in the future.

For the U.S. government, however, advanced chips are not merely commercial products. Their computing power may also be used in military, intelligence, cybersecurity, and other strategically significant fields.

In a report updated in December 2026, the Congressional Research Service identified preserving U.S. technological advantages, slowing the development of relevant Chinese capabilities, and restricting military uses of advanced technology as important considerations behind U.S. export controls.

[Congressional Research Service — U.S. Export Controls and China: Advanced Semiconductors](https://www.everycrsreport.com/reports/R48642.html)

In other words, NVIDIA and the U.S. government are not balancing the same ledger.

Even if selling chips to China benefits the long-term commercial competitiveness of American companies, the U.S. government may conclude that the near-term national-security risk of giving China greater access to advanced computing power outweighs those commercial gains.

The United States may not need to prevent China from developing advanced technology forever.

Merely delaying China’s acquisition of a critical capability could create a strategically valuable window of advantage.

From this perspective, one purpose of export controls is not to purchase a permanent technological monopoly, but to buy time.

![The time window that export restrictions may create](assets/beyond-chips-rethinking-us-china-ai-competition/06-time-window.en.svg)

Figure 6: The time window that export controls may create. Δt represents a potential delay in reaching the same technological threshold; the curves are neither actual data nor forecasts.

From a national-security perspective, this strategy is not meaningless. Even slowing a competitor by a few years may give a country’s military, industrial, and technological systems valuable room to adjust.

From the standpoint of long-term economic and technological competition, however, the strategy’s value depends on two factors: how much time it can buy and what the United States does with that time.

If export controls slow Chinese technological development while also damaging the competitiveness of American companies and encouraging China to accelerate the construction of an independent industrial system, their long-term benefits need to be reassessed.

More importantly, slowing a competitor does not mean accelerating one’s own development.

**A window of time is a strategic resource, not a competitive advantage in itself.**

Suppose the United States succeeds in delaying China’s AI development by five years. What exactly should it do with those five years?

Develop more advanced chips? Train more capable models? Build more data centers?

All of these are important. But from the standpoint of economic competition, the ultimate purpose of developing artificial intelligence is not simply to possess more advanced AI. It is to use AI to solve practical problems, raise productivity, and create greater economic value.

If a country possesses leading AI technology but cannot use it effectively to advance its economy, the economic value of that technological lead may never be fully realized.

This brings us to a deeper question than the competition over chips: As artificial intelligence generates ever greater productive capacity, how can a country actually put that capacity to use?

## 4. Beyond Chips: The Economic Challenge Facing Both China and the United States

### 4.1 When Productivity Growth No Longer Guarantees Social Prosperity

In earlier periods of industrialization, technological progress generally brought greater production efficiency, expanding industries, and new employment opportunities.

Although the gains were unevenly distributed, technological progress improved living standards over the long run by lowering prices, creating new industries, and raising labor productivity.

The development of artificial intelligence may complicate this process.

AI can do more than make workers more productive; in some settings, it can replace them directly.

Suppose a company originally employs 1,000 people and produces one million units of a product a year. After adopting AI and automation systems, it can produce two million units annually with only 500 employees.

![Hypothetical company comparison before and after automation](assets/beyond-chips-rethinking-us-china-ai-competition/07-diagram.en.svg)

Figure 7: A hypothetical automation example. Average wages are assumed to remain unchanged; new employment, price changes, and other income are excluded. The example does not represent AI’s net effect on the economy as a whole.

From the perspective of the individual company, this is a successful technological upgrade. It has cut costs, increased production efficiency, and potentially expanded its profit margins.

But if companies throughout the economy follow the same strategy while displaced workers fail to find new sources of income quickly enough, a question arises:

Who will buy the growing volume of goods and services?

A company’s employees are also consumers of other companies’ products. For an individual business, wages are a cost. For the economy as a whole, they are also an important source of consumer demand.

The wages saved by companies do not, of course, simply vanish.

The gains may become corporate profits, benefit consumers through lower prices, or be invested in new industries that create jobs.

If this process functions smoothly, society as a whole can still benefit from technological progress even as some jobs disappear.

But what happens if the gains created by AI accrue mainly to a small number of companies and capital owners while the incomes of large numbers of ordinary workers decline?

Even if a high-income individual’s earnings rise tenfold, that person will not necessarily purchase ten times as many goods and services. Ordinary households, by contrast, tend to spend a larger share of any additional income on everyday consumption.

If new wealth is not adequately converted into consumer demand or productive investment, companies may be unable to make full use of their expanded productive capacity because the market lacks sufficient demand.

![The economic cycle that insufficient demand may create](assets/beyond-chips-rethinking-us-china-ai-competition/08-diagram.en.svg)

Figure 8: A vicious economic cycle may arise when new jobs, lower prices, investment, and income distribution fail to offset losses in labor income.

This does not mean that artificial intelligence will inevitably cause an economic downturn. Technological progress can also create new occupations, lower prices, and generate new industries and consumer demand.

In societies facing labor shortages, AI may also compensate for some of the productive capacity lost to population aging.

The real question is whether the gains created by technological progress can flow back into the broader economy through these channels.

**Artificial intelligence can address how to produce goods and services more efficiently, but it cannot automatically determine how the resulting wealth should be distributed.**

### 4.2 China’s Challenge: Powerful Productive Capacity and Relatively Weak Consumer Demand

Discussions of China’s long-term competitiveness often focus on advanced chips, lithography systems, and other high-tech fields in which it has yet to achieve breakthroughs.

But China’s long-term economic bottleneck may not lie entirely in its productive capacity.

China already has an enormous manufacturing sector, comprehensive industrial supply chains, and a large pool of engineering talent. Yet household consumption remains relatively weak compared with the country’s productive capacity.

In a February 2026 analysis of the Chinese economy, the International Monetary Fund argued that the prolonged adjustment in the property market and relatively weak social protections had dampened households’ willingness to consume. Stronger healthcare, pension, and unemployment protections could reduce precautionary saving and support consumption. [IMF — How China’s Economy Can Pivot to Consumption-led Growth](https://www.imf.org/en/news/articles/2026/02/18/cf-how-chinas-economy-can-pivot-to-consumption-led-growth)

The property-market adjustment, household income expectations, and social protections all affect households’ willingness to spend.

Under these conditions, even if China raises production efficiency further, it must still consider how to generate enough demand to make full use of that capacity.

The development of artificial intelligence may make this issue more pronounced.

For a manufacturer, using AI to improve efficiency and expand output may generate more revenue and profit when market demand is strong.

When demand is weak, however, greater productive capacity does not necessarily give a company a reason to expand production. Its main incentive for adopting AI may be to cut costs rather than create new lines of business.

Cost reduction is valuable in its own right. But if many companies use AI to reduce labor expenses without simultaneously creating enough new business and employment, the tension between household income and consumer demand may worsen.

Ordinary workers face a similar question.

Suppose an employee learns to use AI tools and reduces an eight-hour task to four hours. What do the remaining four hours represent?

The employee might gain more leisure, earn more by completing additional work, simply be assigned more tasks, or even lose the job because the company no longer needs as many employees.

The technology is the same, but different economic incentives and different ways of distributing the gains can produce entirely different social outcomes.

![Three possible outcomes after efficiency improves](assets/beyond-chips-rethinking-us-china-ai-competition/10-work-and-rewards.en.svg)

The same technological advance may produce different results under different systems of economic incentives.

China’s development of AI can certainly help upgrade manufacturing, increase research efficiency, improve healthcare and public services, and create new industries.

But the extent to which the technology realizes its value depends not only on the capabilities of AI itself, but also on whether companies can earn reasonable returns on investment and whether ordinary households receive tangible gains from productivity growth.

Even if China ultimately overcomes its bottlenecks in advanced chips, it will still need to raise household incomes, strengthen social protections, expand domestic consumption, and improve the efficiency of resource allocation.

These problems will not disappear automatically as AI advances.

### 4.3 America’s Challenge: Technological Leadership and the Distribution of Wealth

The United States faces a similar problem, though in a different form.

It has leading AI companies, a mature enterprise-software market, a globalized capital system, and formidable research capabilities. These advantages make it easier to turn AI into commercial value.

Commercial success in AI can then attract more capital to the field and finance the next generation of research, further reinforcing America’s technological advantages.

But growth in commercial value does not mean that everyone in society benefits equally.

Suppose the United States continues to lead in AI, with technology companies’ profits and market valuations rising steadily while many traditional white-collar jobs are gradually automated away.

If those workers can move successfully into new industries, or if the lower prices and income growth generated by technological progress compensate for their losses, society as a whole can still benefit broadly from AI.

But if new employment opportunities do not absorb displaced workers quickly enough, while the gains from AI remain concentrated among a small number of capital owners and technology platforms, the United States may face more severe income inequality, employment pressures, and insufficient consumer demand.

Even possessing the world’s most advanced AI cannot guarantee that ordinary Americans can afford housing, healthcare, and education. Nor can it guarantee that every worker displaced by technology will find another job.

Technology can reduce the production cost of some goods and services. Housing, land, and healthcare resources, however, are also shaped by supply, institutions, and market structures. Advances in AI will not automatically make them cheaper.

China and the United States therefore face different economic problems, but AI may force both to answer the same question: How can the gains created by technological progress flow into broader economic activity?

|  | Challenges facing China | Challenges facing the United States |
|--------|--------|--------|
| Technological development | Achieving self-reliance in critical technologies and supply chains | Sustaining technological innovation and leadership |
| Industrial development | Improving industrial efficiency and returns on investment | Promoting the broad commercialization of AI |
| Household income | Raising household purchasing power and income expectations | Addressing job displacement and income inequality |
| Economic structure | Balancing investment, exports, and consumption | Balancing returns to capital and labor income |
| Shared challenge | Turning technological progress into social prosperity | Turning technological progress into social prosperity |

For both countries, the ideal path of AI development should not merely raise production efficiency without end. It should allow productivity growth to create a sustainable positive feedback loop throughout the economy.

![An ideal cycle connecting technological gains and economic activity](assets/beyond-chips-rethinking-us-china-ai-competition/09-diagram.en.svg)

Figure 9: An ideal positive feedback loop among technological progress, household income, effective demand, and business investment.

Higher wages are not the only way for households to share in the gains from technology. Those gains can also take the form of lower prices, shorter working hours, better public services, and more stable social protections.

Such changes can raise real living standards and may also unlock new consumer demand, create more business opportunities, and support the next round of technological innovation.

Achieving this requires more than additional chips, more advanced models, and larger data centers. Education, social protection, labor markets, taxation, and income-distribution systems must also adapt to new modes of production.

As AI makes productive capacity increasingly powerful, the ability to use that capacity effectively—and to ensure that more people share in the gains from productivity growth—may become an important factor in long-term economic competitiveness.

## 5. Conclusion: Redefining National Competitiveness in the Age of AI

This brings us back to Jensen Huang’s original argument.

Supplying China with performance-limited chips may help preserve NVIDIA’s ecosystem advantage and global market position, but does not necessarily guarantee long-term U.S. technological leadership.

Restricting China’s access to advanced chips may slow the development of Chinese AI, but it may also prompt China to devote more resources to building an independent technological system.

Both strategies have a rational basis, and both have limitations that cannot be ignored.

From a national security perspective, technological leadership has substantial value in its own right. From the perspective of long-term economic development, however, defining national competitiveness solely in terms of chip performance, model capabilities, and generational technology gaps risks overlooking the deeper changes AI is bringing to the economic system.

In the past, when productive capacity was scarce, raising productivity was itself an important means of advancing society.

In the future, if artificial intelligence substantially reduces the cost of producing goods and services, questions about how to use the resulting capacity and distribute the gains from productivity growth will become increasingly important.

A country may possess the world’s most advanced chips, its most powerful AI, and its most efficient automated factories, yet still face unemployment, inadequate consumption, and unequal wealth distribution.

If the United States succeeds in delaying China’s technological development by five years but fails to use that time to convert its technological advantage into broad and lasting economic gains, how much strategic economic value will those five years truly have?

If China ultimately overcomes the bottleneck in advanced chips but ordinary households do not adequately share in the gains from productivity growth, to what extent will that technological success have improved life across society?

U.S.-China competition in AI should perhaps focus not only on which country can develop artificial intelligence faster, but also on which can make better use of it.

**Technological leadership is one kind of capability. Turning that leadership into broad and sustainable social prosperity is another.**

The latter may prove to be the more difficult challenge facing both China and the United States in the age of artificial intelligence.

## References

1. [Jensen Huang — House Interview Transcript, official release page, December 4, 2026](https://chinaselectcommittee.house.gov/media/press-releases/chairmen-moolenaar-and-mast-release-complete-transcript-of-jensen-huang-transcribed-interview)
2. [U.S. Export Controls and China: Advanced Semiconductors — Congressional Research Service, December 2, 2026](https://www.everycrsreport.com/reports/R48642.html)
3. [How AlphaChip transformed computer chip design — Google DeepMind, September 26, 2024](https://deepmind.google/blog/how-alphachip-transformed-computer-chip-design/)
4. [How China’s Economy Can Pivot to Consumption-led Growth — IMF, February 18, 2026](https://www.imf.org/en/news/articles/2026/02/18/cf-how-chinas-economy-can-pivot-to-consumption-led-growth)
5. [People’s Republic of China: 2025 Article IV Consultation — IMF, February 18, 2026](https://www.imf.org/en/publications/cr/issues/2026/02/17/peoples-republic-of-china-2025-article-iv-consultation-press-release-staff-report-and-574028)
