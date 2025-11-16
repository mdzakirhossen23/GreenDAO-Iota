<div style="display:flex;flex-direction:column; align-items:center;">
<img src="./public/favicon.png" height="250">

</div>



# GreenDAO

## Introduction

**GreenDAO:** GreenDAO - Maximize community impact through decentralized finance



### Problem to be solved - solution
See the presentation we made for the project: [GreenDAO Presentation]( https://www.canva.com/design/DAGSWTEWA98/J3qeVZo0oGd-xyEQX8aJ_w/edit?utm_content=DAGSW)
Community is key for many organisations, specially like NGOs and small organisations. Based on experience and research we found four difficulties:

- Engage and giving members a voice
- Onboard and getting new users (scale)
- The payment and processes are not always transparent for donators
- Get revenue to achieve goals as community

That's why we created: GreenDAO: DAO as a service, to Empower Your Community with Trust

GreenDAO is an innovative Software-as-a-Service (SaaS) platform designed to empower communities with trust through the utilisation of a decentralized autonomous organization (DAO) framework. GreenDAO is integrated with the IOTA infrastructure with the principles of transparency, collaboration, and fairness. GreenDAO enables communities to govern themselves, make decisions collectively, have a transparency payments process and build trust-based ecosystems. Everything in just a couple clicks. Start your DAO today and give everyone in your community a voice.

At its core, GreenDAO serves as a digital infrastructure that facilitates community-led decision-making processes. It leverages blockchain technology to ensure a secure and tamper-resistant environment where participants can engage in transparent governance. By removing intermediaries and centralized authorities, GreenDAO empowers communities to have full control over their operations, enabling them to create a more inclusive and equitable ecosystem.

GreenDAO offers a user-friendly interface that simplifies the management of DAOs, allowing community members to participate and contribute effectively. Through the platform, users can propose, discuss, and vote on various matters, ranging from policy changes, resource allocation, project funding, and even strategic direction. This inclusive decision-making process fosters trust and cooperation among community members, enhancing their sense of ownership and engagement.

By utilising GreenDAO, communities can unlock numerous benefits. They can harness the collective intelligence and diverse perspectives of their members, leading to better decision-making and innovation. Furthermore, GreenDAO promotes inclusivity by providing equal opportunities for participation and influence, irrespective of geographical location or social status. This democratization of power fosters trust, engagement, and a shared sense of purpose among community members.
a
## Technical Description
GreenDAO is a Next.js application that integrates IOTA, Move smart contracts, IPFS, and a WYSIWYG page editor (GrapesJS) to provide decentralized, community-managed DAOs.

- **Frontend:** Built with Next.js (React + TypeScript/JavaScript). Pages and components are located under `pages/` and `components/` respectively. Styles use CSS/SCSS and Tailwind where configured.
- **Smart Contracts:** DAO business logic is implemented in Move. The primary contract source is `contracts/GreenDAO/sources/greendao.move` and test cases live in `contracts/GreenDAO/tests/greendao_tests.move`.
- **IOTA integration:** IOTA client interactions (publishing and querying transactions) are encapsulated in the IOTA context at `contexts/IOTAContext.tsx` and network settings at `contexts/networkConfig.ts`.
- **IPFS:** The project includes an IPFS context at `contexts/IPFSContext.jsx` used for storing and retrieving off-chain assets (uploaded images, page templates, etc.).
- **Page editor (GrapesJS):** A plugin and helpers for GrapesJS are in `components/plugin/gjsPlugin.js`. This enables DAO owners to visually edit and customize their DAO pages.

Implementation notes and workflows:
- Deploying the Move contract: use the Move toolchain and IOTA publish utilities to deploy `greendao.move` to the IOTA testnet (see `contracts/GreenDAO/` for sources and tests).
- Wallet & transactions: the app uses the IOTA SDK inside `contexts/IOTAContext.tsx` to create, sign, and publish transactions for donations, subscriptions, and goal funding.
- Off-chain storage: large assets and custom page HTML/CSS are stored on IPFS via `contexts/IPFSContext.jsx` and referenced from the app by IPFS CID.
- Page customization: GrapesJS saves page templates to IPFS (via the IPFS context) and the UI loads/saves templates through the GrapesJS plugin in `components/plugin/gjsPlugin.js`.

This section focuses on where the core integration points live in the codebase so contributors can quickly find the IOTA/Move/IPFS/GrapesJS glue. See the `pages/` directory for application routes and example usage across the app.


## Tech used
IOTA, Testnet, move, iota wallet, grape js, Next js, TypeScript, Javascript, CSS, SCSS


## Architecture
<div style="display:flex;flex-direction:column; align-items:center;">
<img src="./public/Architecture.jpg">

</div>


## Team info
1. **Zakir Hossain:** Senior full stack developer, blockchain expert



### Demo Link (product is live)
[Visit GreenDAO](https://greendao-iota.vercel.app/)




## Getting Started

First, run :

```bash
npm i
```


Then, run the development server:

```bash
npm run dev
```

