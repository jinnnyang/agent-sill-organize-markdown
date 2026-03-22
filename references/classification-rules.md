# Folder Classification System (IPARA + Johnny Decimal)

Use the document's content and purpose to classify it into one of the following top-level categories.

- **`10_Identity` (身份基石)**: Core personal identity documents.
  - `11_Legal`: Passports, ID cards, driver's license scans.
  - `12_Education`: Diplomas, transcripts, certificates.
  - `13_Career`: Resumes, employment contracts.
  - `14_Health`: Medical records, insurance policies.
  - `15_Finance`: Bank info, property deeds.
  - `16_Relationships`: Marriage certificates, family records.

- **`20_Resources` (外部资源)**: External resources with a low update frequency. The `author` in the metadata is typically a URL. The user and agent should not modify the content beyond formatting. Subdirectories are based on the nature and source of the resource.
  - `21_Books`
  - `22_Manuals`
  - `23_Blogs`
  - `24_Handbooks`
  - `25_Cheatsheets`
  - `26_Readings`
  - `27_Tutorials`
  - `28_Specifications`
  - `29_Papers` (学术论文): Academic papers and pre-prints.

- **`30_Projects` (行动项目)**: Tasks with a defined goal and deadline.
  - `31_Work`: Sub-folders for specific work projects.
  - `32_Personal`: Personal projects like travel planning or learning a new skill.
  - `33_Repository_Analysis`: In-depth analysis of code repositories.
  - `34_Research_Reports`: In-depth research and analysis reports on specific topics.

- **`40_Knowledge` (知识金库)**: Internally generated knowledge with a medium update frequency. The `author` in the metadata is typically 'user' or 'agent'. The content is meant to be modified. Subdirectories are based on the knowledge domain, and documents should represent atomic knowledge.
  - `41_Finance`
  - `42_Blockchain`: Technical documents related to blockchain and cryptocurrency.
    - `Wallets`: Technology, security, and implementation of crypto wallets.
    - `DeFi`: Decentralized Finance protocols, API trading, and smart contract interaction.
  - `43_Machine_Learning`
  - `44_Prompt_Engineering`
  - `45_Snippets`
  - `46_Probability_Theory`
  - `47_Linear_Algebra`

- **`50_Assets` (数字资产)**: Digital creations and media.
  - `51_Media`: Photos, videos, music.
  - `52_Creations`: Personal writings, designs, code projects.
  - `53_Software`: Software licenses, application backups.

- **`99_Archive` (历史档案馆)**: Completed projects and inactive items.
  - This folder should mirror the structure of `30_Projects`.

- **`00_Inbox` (收件箱)**: A temporary holding area for unorganized files. Files should not be classified directly into the Inbox. It is a source, not a destination.
