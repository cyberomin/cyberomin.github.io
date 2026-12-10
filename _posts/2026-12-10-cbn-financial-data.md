---
layout: post
title:  "Nigeria Wants Your Financial Data to Stay in Nigeria. What Does This Really Mean?"
date:   2026-12-10
categories: regulation
tags: [featured]
description: "On June 15, 2026, the Central Bank of Nigeria (CBN) issued a circular introducing new requirements for how financial institutions in Nigeria store and manage payment transaction data. The directive is quite straightforward: payment transaction data generated in Nigeria MUST be stored and managed in Nigeria. Financial institutions have until January 1, 2027, to comply fully"
---
<img src="{{ '/assets/article_images/2026/nigerian-financial-data-security.png' | relative_url }}" alt="Data Security and Localization"/>

On June 15, 2026, the Central Bank of Nigeria (CBN) issued a circular introducing new requirements for how financial institutions in Nigeria store and manage payment transaction data.

The directive is quite straightforward: payment transaction data generated in Nigeria **MUST** be stored and managed in Nigeria. Financial institutions have until **January 1, 2027**, to comply fully.

At first glance, this might sound like another regulatory instruction directed at banks and financial institutions. But it is much bigger than that.

It affects the technology infrastructure powering your bank, the fintech app you use to transfer money (OPay, Kuda, Moniepoint), the payment gateway that processes your online purchases (Flutterwave, Paystack, Monnify), and even the cloud platforms (Amazon Web Services, Microsoft Azure, Google Cloud Platform, Alicloud, Huawei Cloud, etc.) where these companies host their applications.

If you use a mobile banking app, send money through a fintech platform, receive payments from customers, or run a business that accepts online payments, this policy has implications for you.

More importantly, it could change how Nigerian financial technology companies build their products, where they host their infrastructure, and how much they spend keeping their businesses running.

Let's break it down.

## First, what exactly is data localisation?

Data localisation simply means keeping certain types of data within the geographical boundaries of a country.

Think about it this way.

When you transfer ₦50,000 from your bank account to another person's account, several things happen behind the scenes.

Your bank receives the instruction, verifies that you have enough money, checks the recipient's details &mdash; account number &mdash;, processes the transaction, updates your account balance and sends confirmation that the transfer was successful.

Every one of these activities generates information.

For example:

- The amount you transferred.
- The account you transferred from.
- The account that received the money.
- The date and time of the transaction.
- The transaction reference number.
- Whether the transaction was successful or failed.
- The records used to investigate a failed transaction or resolve a dispute.

Collectively, this information is what the CBN refers to as payment transaction data.

Now, here is where it gets interesting.

Many financial technology companies do not necessarily keep this information on computers physically located in Nigeria.

They use cloud service providers such as Amazon Web Services (AWS), Google Cloud Platform (GCP), Microsoft Azure and other hosting providers.

A Nigerian fintech could have its entire application running on AWS servers in Europe, while another could have its databases hosted in the United States.

This arrangement has allowed companies to build and scale products without necessarily investing in their own physical infrastructure.

The new CBN directive changes the rules for regulated payment transaction data generated in Nigeria.

It is no longer enough to have your company registered in Nigeria, employ Nigerian staff and serve Nigerian customers. The relevant payment data and the systems managing it must also meet the localisation requirements.

## What exactly is the CBN asking financial institutions to do?

One important thing to understand is that the CBN is not simply asking banks and fintechs to move their databases to Nigeria.

The requirement goes much further.

According to the CBN's Frequently Asked Questions document, the complete lifecycle of payment transaction data must remain within Nigeria and under Nigerian governance, operational control, administration, security management and regulatory oversight.

The CBN describes this lifecycle as:

**Creation → Storage → Usage → Sharing → Archiving → Destruction.**

In simple English, this means the data must be managed locally from the moment it is created until the moment it is eventually deleted.

Let's look at some of the implications.

### 1. Your main database must be in Nigeria

The primary database containing regulated Nigerian payment transaction records must be hosted locally.

For example, if a fintech processes 100,000 transactions daily, the relevant transaction records and supporting systems must be managed in Nigeria.

It is not sufficient to have the company's main application running in Lagos while the database processing and storing the transactions sits in London.

### 2. Your backups must also be in Nigeria

This is particularly interesting.

Most technology companies maintain backups of their databases in different geographical locations.

The reason is simple: if something happens to the primary server, the company can recover its information from another location.

For example, a fintech might host its main database in London and maintain a backup in Frankfurt.

If the London infrastructure goes down, it can restore operations from Frankfurt.

Under the CBN directive, this arrangement will no longer be acceptable for regulated Nigerian payment transaction data.

The FAQ specifically states that backups, disaster recovery environments, archives, business continuity repositories and replicated databases must also be located within Nigeria.

In other words, you cannot keep your main database in Lagos and your backup in London.

Both must meet the localisation requirements.

### 3. Even your monitoring and security systems are affected

This is one of the less obvious parts of the policy.

When a financial application processes transactions, it generates additional information that helps engineers understand what is happening.

For example:

- Application logs.
- Database logs.
- Security records.
- Fraud detection information.
- Monitoring and diagnostic information.
- Transaction audit trails.

These records help engineers investigate failed transactions, identify suspicious activities and understand why a system is behaving in a particular way.

The CBN FAQ explicitly includes these supporting datasets within the localisation requirements where they can store, reconstruct, support or reproduce regulated payment transactions.

So, moving the main database to Nigeria while continuing to replicate relevant transaction logs and monitoring data to servers abroad may not satisfy the directive.

### 4. Foreign technical support must be carefully managed

Many Nigerian fintech companies have engineers, infrastructure providers and technical support teams located outside the country.

For example, a Nigerian fintech could have its production infrastructure in Lagos but rely on an engineering team in the United Kingdom to manage its databases.

The CBN does not say that every foreign technical support arrangement must automatically end.

However, financial institutions must ensure that these arrangements do not result in unauthorised offshore storage, replication, migration, synchronisation, retention or transmission of regulated payment transaction data.

Appropriate access restrictions, monitoring, audit trails and security controls must be maintained.

This means companies will have to pay closer attention to who can access their production environments, where those people are located and what information they can access.

## Does this mean Nigerian banks and fintechs can no longer use AWS, Google Cloud or Azure?

No. And this is probably one of the most important clarifications in the CBN document.

The CBN has explicitly stated that financial institutions can continue using third-party providers, including:

- Cloud service providers.
- Data centre operators.
- System integrators.
- Outsourced technology providers.
- Payment processing companies.
- Switching companies.

The CBN also adopts what it describes as a technology-neutral approach.

This means it does not prescribe a particular cloud provider or require every financial institution to build its own data centre.

Public cloud, private cloud, hybrid cloud, community cloud and multi-cloud arrangements are all acceptable, provided they meet the localisation requirements.

So, AWS is not prohibited. Neither are Google Cloud or Microsoft Azure.

The important question is no longer simply which cloud provider you use.

It is where the relevant data is stored, where it is processed, how it is managed and whether the financial institution can demonstrate compliance.

This distinction is important because using a cloud provider with a local presence does not automatically make your entire infrastructure compliant.

## What does this mean for AWS, Google Cloud and Microsoft Azure?

To understand the implications for these companies, we need to understand how cloud computing works.

Cloud providers operate large data centres across different parts of the world. Rather than buying physical servers, a business can rent computing power, storage and other technology services from these providers.

For example, a Nigerian fintech can rent servers in Europe, deploy its application, connect a database and start processing transactions without purchasing a single physical server.

This is one of the reasons cloud computing has been so useful to startups.

It reduces the amount of money required to get started and allows businesses to increase or reduce their computing capacity as demand changes.

However, cloud infrastructure is organised geographically.

AWS, Google Cloud and Azure have different regions around the world. A region is essentially a geographical location where a cloud provider operates infrastructure.

For example:

- AWS operates an Africa region in Cape Town, South Africa.
- Google Cloud operates an African region in Johannesburg, South Africa.
- Microsoft Azure operates regions in Johannesburg and Cape Town, South Africa.

AWS also has a Local Zone in Lagos, Nigeria. This is an extension of its Cape Town parent region, designed to bring selected cloud services closer to users in Lagos.

These facilities and regions are useful to Nigerian businesses, but their existence does not automatically satisfy the CBN directive.

Why?

Because the CBN is concerned about more than the physical location of a server.

It wants the complete lifecycle of regulated payment transaction data to remain under Nigerian operational and regulatory control.

Consider a fintech using AWS.

It could deploy its application using infrastructure physically located in Lagos, but configure its database backups to replicate to Cape Town.

It could also send its application logs to a monitoring service operating in another country.

Or it could give an offshore engineering team unrestricted access to its production database.

Even though some of the infrastructure is physically located in Nigeria, these arrangements could create compliance problems.

The same considerations apply to Google Cloud, Azure and other providers.

### The opportunity for cloud providers

This policy presents an interesting opportunity for global cloud providers.

There is now a regulatory-driven reason for Nigerian financial institutions to demand more local infrastructure.

AWS, Google Cloud and Microsoft Azure could respond by expanding their local infrastructure capabilities, working with Nigerian data centre operators, or providing more services that can be operated within Nigeria under appropriate governance arrangements.

Local cloud providers could also benefit from the demand.

However, cloud providers should not assume that simply offering server space in Nigeria is enough.

They will need to demonstrate that their services can support the requirements around data residency, access management, backups, disaster recovery, security, monitoring and regulatory oversight.

The CBN also makes it clear that outsourcing does not transfer regulatory responsibility.

A bank cannot simply tell the regulator that AWS is responsible for its data.

The bank remains accountable.

This will make vendor selection, cloud contracts, service-level agreements and technical due diligence much more important.

## What does this mean for Nigerian fintech companies?

This is where the policy becomes particularly interesting.

Over the last decade, Nigeria has experienced tremendous growth in financial technology.

We have seen the emergence of digital banks, payment gateways, lending platforms, merchant payment solutions, remittance companies and other financial products.

Many of these companies were built using cloud infrastructure from day one.

Unlike traditional banks, which may have operated physical data centres for years, newer fintech companies often built their entire technology stack on AWS, Azure or Google Cloud.

Some use dozens or even hundreds of small services that communicate with one another.

For example, a fintech could have separate services responsible for:

- User authentication.
- Account management.
- Payment processing.
- Transaction monitoring.
- Fraud detection.
- Credit scoring.
- Notifications.
- Reporting and analytics.

All these services may communicate with different databases and external systems.

Moving such an infrastructure is not as simple as copying files from one computer to another.

The company must understand how the different services communicate, identify where data is generated and stored, and ensure that moving the infrastructure does not interrupt its operations.

The CBN itself acknowledges these challenges in its FAQ.

It specifically identifies the difficulty of migrating complex systems without causing downtime, as well as the risk of losing transactions during high-volume migration activities.

For fintech companies, I see several important implications.

### 1. Infrastructure migration will become a major engineering project

Companies that built their products entirely on offshore cloud infrastructure will need to review their architecture.

They will have to identify:

- Where their production databases are hosted.
- Where transaction logs are stored.
- Where backups are maintained.
- Where their monitoring and security systems send information.
- Which external services receive payment transaction data.
- Which teams have access to the production environment.

This will require serious engineering work.

For some companies, it could mean migrating their entire production infrastructure.

For others, it might involve redesigning specific services and moving only the affected workloads.

The approach will depend on the company's existing architecture and the scope of its regulated activities.

### 2. Operating costs could increase

Running infrastructure in Nigeria could introduce additional costs for some companies.

Cloud infrastructure costs are influenced by several factors, including computing capacity, storage, bandwidth, support and the availability of services.

Companies that currently benefit from established cloud regions abroad may have to evaluate the cost of running equivalent workloads locally.

They may also need to invest in:

- Local hosting and infrastructure.
- Additional security controls.
- Local backup and disaster recovery facilities.
- Engineering and migration expertise.
- Compliance monitoring.
- Vendor management.

There is no guarantee that local hosting will always be more expensive. It will depend on the provider, architecture, workload and commercial arrangement.

But companies should prepare for the possibility that their infrastructure budgets will change.

For early-stage fintechs operating with limited funding, this could be significant.

### 3. Some existing cloud arrangements may need to change

The CBN specifically addresses companies that already have multi-year contracts with cloud providers and hosting companies.

Its position is clear: existing contracts do not exempt regulated financial institutions from compliance.

In other words, a fintech cannot argue that it has three years remaining on its AWS contract and therefore cannot comply with the new requirements.

Companies will need to review their existing agreements and determine whether their providers can support the required local infrastructure and operational arrangements.

This could involve renegotiating contracts, changing service configurations or engaging alternative providers.

### 4. Smaller fintechs may face a bigger burden

A large bank can afford to maintain a sizeable infrastructure and compliance team.

A smaller fintech may have only a handful of engineers responsible for building products, maintaining infrastructure and supporting customers.

Now, those same engineers may have to spend considerable time reviewing infrastructure, planning migrations, testing backups and documenting compliance.

This is not necessarily a reason to discourage innovation, but it does mean that infrastructure and regulatory compliance will become more important considerations when starting a fintech.

Building a financial product is no longer just about writing good software and acquiring customers.

Companies must also think carefully about where their data lives and how their infrastructure is governed.

### 5. Fintechs will need to pay more attention to third-party vendors

A fintech may not directly host every component of its technology stack.

It could rely on external providers for:

- Identity verification.
- Fraud detection.
- Payment processing.
- Transaction notifications.
- Analytics.
- Customer support.
- Credit assessment.

Some of these services may receive or process information generated from payment transactions.

Companies will need to understand exactly what information is shared with these vendors and whether those arrangements comply with the new requirements.

It will no longer be sufficient to simply integrate an external API and assume that the vendor's infrastructure is outside the company's regulatory responsibility.

## What about international fintech companies operating in Nigeria?

The CBN has also addressed this.

Some international financial institutions operate using shared infrastructure across multiple countries.

For example, a financial services group could have a central technology platform serving customers in Nigeria, Ghana, Kenya and South Africa.

The Nigerian subsidiary might use the same infrastructure as its other international subsidiaries.

Under the new requirements, being part of an international group does not exempt the Nigerian entity.

Payment transaction data generated in Nigeria must still be processed, stored and managed in Nigeria.

Where the international group needs information for consolidated reporting, risk management or other legitimate purposes, the Nigerian entity should perform the relevant processing locally and share only the necessary outputs or records with the group, subject to applicable legal requirements.

This could require international fintechs to rethink how their global technology infrastructure is organised.

## Does this affect international payments and remittances?

Yes, but the CBN recognises that international payments cannot operate without some information being exchanged across borders.

Consider someone in the UK sending money to a beneficiary in Nigeria.

The transaction may involve international banks, remittance companies, payment networks and local financial institutions.

It would be unrealistic to suggest that no information can ever leave Nigeria when a cross-border payment is involved.

The CBN therefore provides for necessary information sharing.

Where international card schemes, correspondent banks, remittance partners, SWIFT infrastructure or other legitimate third parties are required to complete a transaction, only the information necessary for those purposes should be transmitted.

The same principle applies to chargebacks, fraud investigations and dispute resolution.

The important distinction is that legitimate cross-border information exchange is not permission to move the entire Nigerian payment transaction database offshore.

## What does this mean for everyday Nigerians?

At this point, you might be wondering: what does all this mean for me?

After all, most people are not particularly interested in where their bank's database is hosted.

They just want to transfer money, pay for things and receive their salaries without problems.

There are several possible implications.

### 1. Your banking experience should remain largely the same

The policy does not introduce a new process for transferring money or using your banking application.

You should not have to change how you use your bank or fintech app simply because the company has moved its infrastructure.

The intention is to change where and how financial institutions manage payment information, not how customers initiate everyday transactions.

### 2. There could be temporary disruptions during migration

This is probably the most immediate concern.

Moving a financial institution's production infrastructure is a sensitive operation.

Imagine transferring money while your bank is moving its transaction database from one cloud region to another.

If the migration is not properly planned, some services could experience downtime, delays or temporary interruptions.

The CBN recognises this risk.

Its FAQ specifically highlights the danger of transaction loss during high-volume migration activities.

It notes that even a 1% failure rate during live database migration could create significant risks for the payment system.

This is why financial institutions must carefully plan, test and validate their migrations.

Customers may experience temporary service disruptions, although the policy itself does not mean that such disruptions are inevitable.

### 3. Your payment information could be subject to stronger local oversight

One of the objectives of the policy is to ensure that Nigerian payment transaction data remains accessible to Nigerian regulators and subject to Nigerian governance and oversight.

This could make it easier for the CBN to supervise the systems supporting financial transactions.

It also strengthens the regulator's ability to require evidence and investigate issues relating to regulated payment activities.

However, data localisation should not be confused with a guarantee that customer information cannot be compromised.

Keeping data in Nigeria does not automatically make it secure.

Financial institutions must still implement proper cybersecurity, access controls, encryption, monitoring and other security measures.

### 4. The policy does not mean all your personal information must stay in Nigeria

This is an important distinction.

The CBN FAQ specifically addresses payment transaction data generated within Nigeria and the related datasets required to support regulated payment activities.

It should not be interpreted as a blanket instruction that every piece of information belonging to every Nigerian must be hosted locally.

Other laws and regulations, including the Nigeria Data Protection Act 2023, also govern how personal information is collected, processed, stored and transferred.

The scope of this particular CBN directive should therefore be understood within the context of regulated payment transaction data.

## An opportunity for Nigerian data centres and cloud companies

Beyond banks and fintechs, I think this policy could have a significant impact on Nigeria's broader technology ecosystem.

For years, Nigerian technology companies have relied heavily on infrastructure located outside the country.

There are several reasons for this.

Global cloud providers have mature infrastructure, extensive service offerings, established security capabilities and economies of scale that are difficult for smaller local providers to replicate.

However, this has also meant that a significant portion of the infrastructure supporting Nigeria's digital economy is hosted elsewhere.

The CBN directive creates a stronger commercial incentive for local infrastructure investment.

If banks, fintechs and payment processors must host regulated payment data locally, there will naturally be increased demand for:

- Data centre capacity.
- Local cloud computing services.
- Storage infrastructure.
- Backup and disaster recovery facilities.
- Cybersecurity services.
- Network infrastructure.
- Cloud migration and systems integration.
- Managed infrastructure services.

This is an opportunity for Nigerian technology companies.

But there is a difference between having a data centre and having the infrastructure required to support a modern financial services industry.

Financial institutions require reliability, security, redundancy, connectivity and the ability to recover quickly when something goes wrong.

A data centre that cannot guarantee reliable power or maintain service during an outage will not be sufficient for a bank processing millions of transactions.

The CBN's FAQ acknowledges these challenges.

It notes that local infrastructure capacity is unevenly distributed and concentrated largely in Lagos.

It also highlights power reliability and geographical distribution as important constraints.

The document estimates that about 75% of Nigeria's data centres are concentrated in Lagos.

This creates another challenge.

If a financial institution hosts its primary infrastructure in Lagos, it cannot simply put its backup in another facility within the same city and assume that it has achieved meaningful geographical redundancy.

A major incident affecting the city could affect both locations.

Financial institutions need independent disaster recovery arrangements within Nigeria.

This creates opportunities for infrastructure development outside Lagos, particularly in locations such as Abuja, Port Harcourt, Benin, Calabar, Kano, etc.

## Is Nigeria ready for this?

This is probably the biggest question.

The policy has a clear objective, but achieving it requires more than issuing a circular.

There are practical challenges that need to be addressed.

### Power supply

Data centres consume significant amounts of electricity.

They require reliable power around the clock, even when the national grid fails.

In Nigeria, this often means maintaining alternative power infrastructure, including generators and other backup systems.

The cost of providing reliable power could affect the pricing of local cloud services.

### Connectivity

Financial institutions need fast and reliable connections between their offices, data centres, payment networks and other service providers.

Nigeria has an advantage in international connectivity, with multiple submarine cables landing in Lagos.

However, local connectivity between different parts of the country also needs to be reliable.

### Disaster recovery

A proper disaster recovery strategy requires more than maintaining a second copy of your database.

The backup infrastructure must be sufficiently independent from the primary environment to survive major incidents; flood, fire, etc.

This requires investment in facilities across different geographical locations.

### Technical expertise

Migrating complex financial systems requires experienced engineers, cloud architects, database administrators, security specialists and systems integrators.

There will be increased demand for people and companies with the expertise to undertake these migrations without disrupting financial services.

These are not insignificant challenges.

But they also represent opportunities to build stronger domestic technology capabilities.

## Will the CBN provide financial support to local cloud providers?

Interestingly, the CBN addressed this question directly.

Its response was that it is not offering direct financing, financial guarantees or subsidies to Nigerian cloud providers, system integrators or data centre operators.

Instead, the regulator intends to use regulatory-driven demand as a way to encourage private investment and foreign direct investment into the sector.

In simple terms, the CBN is creating a market for local infrastructure by requiring regulated financial institutions to use infrastructure that meets its localisation requirements.

The expectation is that investors and private companies will respond to that demand by expanding their capacity.

The CBN also makes an important distinction between its own regulatory mandate and the wider government's digital infrastructure plans.

It recognises that it does not have direct authority over every government ministry or agency.

However, it sees the financial services localisation requirement as a potential catalyst for Nigeria's broader National Sovereign Cloud Initiative, working alongside NITDA.

The Federal Government's National Digital Cloud Policy also provides a wider framework for developing local cloud infrastructure, attracting investment and strengthening Nigeria's digital capabilities.

## What happens if a financial institution fails to comply?

The deadline is January 1, 2027.

The CBN FAQ is quite firm on this point.

It acknowledges that different institutions have different levels of technical complexity and readiness. However, it states that the implementation date remains in force and that phased, risk-based compliance will not be permitted as a substitute for meeting the deadline.

This is particularly important for institutions that have built their entire technology infrastructure around offshore cloud services.

They have a limited amount of time to assess their current architecture, negotiate with providers, plan migrations, test their systems and demonstrate compliance.

The regulator also expects institutions to maintain documentary and operational evidence of compliance.

This includes:

- Infrastructure architecture diagrams.
- Data flow maps.
- Cloud deployment records.
- Vendor agreements.
- Access control records.
- Security and monitoring logs.
- Backup and disaster recovery documentation.
- Audit reports and risk assessments.

In other words, it is not enough to say that your infrastructure is now hosted in Nigeria.

You must be able to demonstrate it.

The responsibility also remains with the regulated financial institution, even where it outsources its infrastructure to a third party.

## So, what does the future look like?

I think this policy represents an important moment for Nigeria's financial technology and cloud infrastructure industries.

For years, Nigerian fintech companies have benefited from the ability to build products on global cloud infrastructure without worrying too much about where their servers were physically located.

That flexibility helped many startups get to market quickly, scale their products and serve millions of customers.

The new directive introduces a different set of considerations.

Companies must now think about data residency, infrastructure governance, local hosting capacity, disaster recovery and regulatory oversight as part of their technology architecture.

For banks and fintechs, this will mean additional engineering work and potentially higher infrastructure costs.

For cloud providers such as AWS, Google Cloud and Microsoft Azure, it creates an opportunity to expand their local infrastructure offerings and develop partnerships with Nigerian data centre operators.

For local technology companies, it creates demand for cloud hosting, cybersecurity, systems integration, infrastructure management and other services.

And for Nigeria, it presents an opportunity to develop a stronger domestic digital infrastructure industry.

However, we must be careful not to confuse data localisation with digital sovereignty or technological independence.

Keeping data in Nigeria is one thing. Having the infrastructure, expertise, capital, reliable electricity and technology capabilities to build and operate that infrastructure independently is another.

The success of this policy will depend on how well these pieces come together.

Ultimately, the goal should not just be to move servers from Europe or America to Nigeria.

It should be to build an environment where Nigerian financial institutions can operate securely, reliably and efficiently, while the country develops the infrastructure and expertise required to support its growing digital economy.

And that, in my opinion, is where the real opportunity lies.

---

### Further reading and sources

1. [Central Bank of Nigeria – FAQs on the Data Localisation Circular, June 15, 2026 (updated November 4, 2026)](https://www.cbn.gov.ng/Out/2026/CCD/FAQ%20Data%20Localisation%20Updated%2004-11-2026.pdf)
2. [Central Bank of Nigeria – Data Localisation Circular](https://www.cbn.gov.ng/Out/2026/CCD/CIRCULAR%20ON%20INTRODUCTION%20OF%20MARKET%20STRUCTURE%20REQUIREMENTS,%20DATA%20LOCALISATION,%20ULTIMATE%20BENEFICIAL%20OWNERSHIP%20DISCLOSURE,%20AND%20SYSTEMIC%20OVERSIGHT%20MEASURES%20IN%20THE%20NIGERIA%20PAYMENTS%20SYSTEM.pdf)
3. [Federal Ministry of Communications, Innovation and Digital Economy – National Digital Cloud Policy](https://fmcide.gov.ng/federal-government-unveils-national-digital-cloud-policy-to-drive-investment-digital-sovereignty-and-government-transformation/)
4. [NITDA – National Cloud Technical Guidelines](https://nitda.gov.ng/wp-content/uploads/2025/10/National-Cloud-Technical-Document-Sep-30-2025.pdf)
5. [AWS – Global Infrastructure and Regions](https://aws.amazon.com/about-aws/global-infrastructure/)
6. [AWS – Local Zones Locations, including Lagos](https://aws.amazon.com/about-aws/global-infrastructure/localzones/locations/)
7. [Google Cloud – Available Cloud Locations](https://cloud.google.com/about/locations)
8. [Microsoft Azure – List of Azure Regions](https://learn.microsoft.com/en-us/azure/reliability/regions-list)
9. [The Punch – CBN maintains January 1, 2027 data localisation deadline](https://punchng.com/cbn-maintains-deadline-for-local-data-storage/)

*Note: This article explains the CBN's published FAQ and related public policy documents in plain language. It is an explanatory article, not legal or regulatory advice. Where there is any inconsistency, the original CBN circular and applicable laws take precedence.*