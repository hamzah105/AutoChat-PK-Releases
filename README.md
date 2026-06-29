# AutoChat PK Releases

**AutoChat** is a Windows desktop application for business messaging automation, designed especially for Pakistani small and medium-sized businesses that rely on WhatsApp for customer communication.

This repository is used only for publishing official public releases of AutoChat. The source code, development history, internal files, and private build logic are not included in this repository.

Users can download compiled AutoChat builds, installers, ZIP packages, and release assets from the **Releases** section.

---

## About AutoChat

AutoChat helps businesses manage WhatsApp customer conversations more efficiently through a desktop dashboard. It is designed for local retail and service businesses that receive repeated customer questions about products, prices, availability, delivery, order details, and supplier-dependent requests.

The project is currently focused on Pakistani SMEs, where WhatsApp is often the main customer support and sales communication channel.

AutoChat supports English, Urdu, Roman Urdu, and mixed-language customer conversations, while keeping replies polite, professional, and business-safe.

---

## Current Status

AutoChat is currently in an active development and pilot-release stage.

The application is not presented as a final finished product yet. It is a working desktop pilot build prepared for controlled real-world testing with businesses.

The first pilot direction is focused on home interior and retail use cases, including businesses that handle bedding, bedsheets, blankets, bed covers, sofa covers, curtains, cushions, carpets, mats, and similar product categories.

---

## Main Features

### WhatsApp Desktop Automation

AutoChat connects with WhatsApp through a QR-based desktop session.

Supported WhatsApp-related features include:

* WhatsApp QR connection
* Incoming and outgoing message handling
* Customer message tracking
* Old-message filtering after app launch
* Own-message detection
* Empty-message and unsupported-media filtering
* Supplier contact detection
* Prevention of accidental customer-style auto-replies to supplier contacts
* Pakistani phone number normalization, including formats such as `0312...`, `+92312...`, and `92312...`

---

### Business Profile Settings

Business owners can customize AutoChat for their own shop or company without changing the source code.

The business profile can include:

* Business name
* Brand name
* Website
* Shop location
* Google Maps URL
* Shop timings
* Business type
* Product categories
* Shipping policy
* Support tone
* Preferred language style
* Customer service instructions

This allows AutoChat to respond according to the actual business context instead of acting like a generic chatbot.

---

### AI Reply System

AutoChat includes an AI-powered reply system designed for business-safe customer support.

The AI reply system can:

* Understand customer questions
* Use business profile information
* Use product catalog data
* Use saved business knowledge
* Use customer-specific memory
* Draft customer replies
* Reply in English, Urdu, Roman Urdu, or mixed language
* Maintain a respectful Pakistani customer-service tone

The system is designed to avoid overly casual or personal language. It aims to use respectful phrases such as:

* `aap`
* `ji`
* `please`
* `zaroor`
* `shukriya`

AutoChat is also designed to avoid unsafe or unprofessional words such as:

* `tu`
* `tera`
* `abe`
* `yaar`

---

### Product Catalog Manager

AutoChat includes a product manager that allows the business owner to add and manage products directly from the desktop app.

Product entries can include:

* Product name
* Category
* Price
* Stock status
* Description
* Product URL
* Tags
* Search keywords

The catalog system helps AutoChat answer product-related questions using verified business data.

Example product categories may include:

* Bedsheets
* Blankets
* Bed covers
* Sofa covers
* Curtains
* Cushions
* Carpets
* Mats
* Home interior products

---

### Smart Product Search

AutoChat includes smart product matching so customer questions can be matched with relevant catalog items.

The search system is designed to handle:

* Roman Urdu wording
* English wording
* Mixed-language messages
* Product synonyms
* Plural and singular differences
* Informal customer phrasing
* Size-related terms
* Category-related searches
* Product tag matching

This helps customers ask natural questions while AutoChat still finds the closest relevant product information.

---

### Stock and Price Safety

AutoChat is designed not to invent sensitive business information.

The system avoids making unverified claims about:

* Live stock
* Exact prices
* Delivery timelines
* Supplier availability
* Internal cost
* Margins
* Procurement details

If stock, price, or delivery information is not confirmed, AutoChat can respond safely and ask the customer to wait for confirmation.

---

### Human Control Modes

AutoChat includes multiple operating modes so businesses can decide how much control they want.

| Mode          | Description                                                                        | Best For                                            |
| ------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------- |
| Manual Mode   | Messages are saved, but AutoChat does not generate or send replies automatically.  | Setup, testing, or sensitive conversations          |
| Approval Mode | AutoChat generates editable AI drafts and waits for owner approval before sending. | Recommended for first pilots and real-store testing |
| Auto Mode     | AutoChat generates and sends replies automatically.                                | Later use after enough training and trust           |

For early business deployment, **Approval Mode** is recommended.

---

### Chat Dashboard

The chat dashboard allows the business operator to manage customer conversations from the desktop app.

It can support:

* Customer list
* Message history
* Pending AI drafts
* Manual replies
* Approval-based sending
* Customer-specific notes
* Customer memory display
* Safer supervision before sending automated replies

---

### Customer Memory

AutoChat supports customer-specific memory.

This can include:

* Customer preferences
* Past order notes
* Address or area notes
* Warnings
* Special instructions
* Important business notes

Customer memory is scoped to each customer contact, helping prevent information from one customer being used in another customer’s conversation.

This is important for personalization and privacy.

---

### Training Inbox

AutoChat includes a training inbox that helps the business owner improve the system over time.

When AutoChat cannot confidently answer a question, the owner can save the correct answer as:

* FAQ
* Policy
* Product knowledge
* General business knowledge
* One-time reply
* Customer memory

This creates a controlled learning process where the business owner approves knowledge before it becomes reusable.

---

### Supplier Desk

AutoChat includes a supplier desk for supplier-dependent workflows.

This feature is useful when a customer asks something that requires supplier confirmation, such as availability, special order details, or fulfillment timing.

The supplier desk can help with:

* Creating supplier cases
* Sending supplier queries
* Saving supplier replies
* Generating customer-safe updates
* Hiding supplier names from customers
* Hiding internal cost and margin details
* Preventing internal business information from leaking into customer replies

This allows the business to coordinate supplier-side work while still sending professional customer-facing updates.

---

### Voice Note Transcription

AutoChat supports customer voice-note transcription.

This is especially useful for Pakistani businesses because many customers prefer sending voice notes instead of typing long messages.

Voice-note support can:

* Receive customer voice notes
* Transcribe voice messages into text
* Save transcripts in chat
* Pass transcripts into the same AI reply pipeline used for text messages

Voice replies are treated as an optional/premium capability and may depend on API availability and voice provider limits.

---

### Trial and License System

AutoChat includes an early commercial licensing foundation.

Supported licensing-related functionality includes:

* Development mode
* Trial mode
* Licensed mode
* Device ID generation
* License activation screen
* Trial usage limits
* Reply-count or customer-count restrictions
* Offline license activation foundation

This helps prepare AutoChat for real business deployment and commercial testing.

---

### Windows Desktop Build

AutoChat is designed as a Windows desktop application.

Release assets may include:

* Windows installer
* `.exe` setup file
* Portable build
* ZIP package
* Release notes
* Setup instructions
* License information

Please check the **Releases** section for the latest available build.

---

## How to Download

1. Open this repository.
2. Go to the **Releases** section.
3. Select the latest AutoChat release.
4. Download the installer, ZIP file, or release asset provided.
5. Follow the setup instructions included with the release.

---

## Recommended Pilot Settings

For first-time business testing, the recommended setup is:

* Auto Reply: Enabled
* Approval Mode: Enabled
* Voice Transcription: Enabled
* Voice Replies: Disabled
* License: Activated
* Human review: Required before sending AI-generated replies

This setup allows the business to test AutoChat safely while keeping the owner or operator in control.

---

## Intended Users

AutoChat is designed for:

* Pakistani SMEs
* Local retailers
* WhatsApp-based businesses
* Home interior stores
* Bedding and textile sellers
* Product-heavy shops
* Small customer-support teams
* Businesses without advanced CRM systems
* Owners who want AI support but still want human supervision

---

## Why AutoChat Exists

Many local businesses receive the same customer questions again and again:

* Is this product available?
* What is the price?
* Do you have this size?
* Can you deliver?
* Where is your shop?
* What are your timings?
* Can you confirm stock?
* Can you check with supplier?
* Do you have more designs?

AutoChat is built to reduce manual reply load while keeping communication polite, accurate, and safe for the business.

---

## Safety and Responsible Automation

AutoChat is designed with human control and business safety in mind.

The system aims to:

* Avoid fake stock claims
* Avoid invented prices
* Avoid false delivery promises
* Avoid leaking supplier details
* Avoid exposing internal cost or margins
* Avoid using one customer’s memory for another customer
* Avoid replying to suppliers like normal customers
* Allow the owner to approve replies before sending
* Let the owner train the system with verified knowledge

Automation should support the business, not replace responsible human judgment.

---

## Roadmap

Planned improvements may include:

* Product import using CSV or JSON
* Catalog export
* Product template download
* Improved onboarding
* API key settings screen
* SQLite database migration
* Encrypted API key storage
* Better installer packaging
* Logs dashboard
* Error reporting
* Product images
* Per-customer bot control
* Advanced approval rules
* Supplier reply auto-linking
* Online license server
* Subscription plans
* Automatic updates
* Telegram support
* Messenger support
* Instagram DM support
* Website chat support

---

## Source Code

The source code for AutoChat is not published in this repository.

This repository is for public release distribution only. It does not contain:

* Source code
* Development history
* Private branches
* Build scripts
* Internal configuration
* API keys
* Private business data
* Training data
* Customer data

---

## Support

For support, installation help, bug reports, feature requests, or business inquiries, please contact the project maintainer.

If the issue tracker is enabled, users may open an issue with:

* AutoChat version
* Windows version
* Description of the problem
* Screenshot, if needed
* Steps to reproduce the issue

Please do not share private customer data, WhatsApp messages, API keys, license keys, or business-sensitive information in public issues.

---

## Disclaimer

AutoChat is currently under active development.

The released builds are provided for testing, pilot deployment, and controlled business use. Features may change across versions.

Users are responsible for reviewing AI-generated replies before sending them, especially during early deployment. Approval Mode is recommended for first-time use.

AutoChat does not guarantee perfect replies, live stock accuracy, pricing accuracy, delivery confirmation, or supplier availability unless that information has been verified by the business.

---

## Repository Purpose

This repository exists only to host official public release files for AutoChat.

For the latest version, please visit the **Releases** section.
