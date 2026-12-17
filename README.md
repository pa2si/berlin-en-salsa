to Do:

- make a CMS with payload and vercel blob for the shop
  - my-website/
    ├── app/
    │ ├── (frontend)/
    │ │ ├── page.tsx
    │ │ └── shop/
    │ │ ├── page.tsx
    │ │ └── [slug]/
    │ │ └── page.tsx
    │ └── (payload)/
    │ ├── admin/
    │ │ └── [[...segments]]/
    │ │ └── page.tsx
    │ └── api/
    │ └── [...slug]/
    │ └── route.ts
    ├── collections/
    │ ├── Products.ts
    │ └── Media.ts
    ├── payload.config.ts
    ├── next.config.ts
    └── package.json

v.4.1.8

- update next.js 16.5.2

v.4.1.7

- update next.js 16.5

v.4.1.6

- email in datenschutz Mailchimp section replaced

v.4.1.5

- changed Pauls name in Datenschutz to the Verein

v.4.1.4

- next patch -> next@16.4.5

v.4.1.3

- update next and eslint-config-next to 16.4.4

v.4.1.2

- modified links in colaborations.tsx

v.4.1.1

- updated typescript 5 to typescript@6.0.3

v.4.1.0
chore: update dependencies for Node 26

- next 16.4.1 -> 16.4.3
- tailwindcss 4 -> 4.3.3, @tailwindcss/postcss 4 -> 4.3.3
- eslint-config-next 16.4.1 -> 16.4.3
- @types/node ^20 -> ^26
- framer-motion 12.19.2 -> 14.9.0
- next-intl 4.3.6 -> 4.14.9
- @neondatabase/serverless 1.1.0 -> 1.2.0
- react, react-dom 19.3.0 -> 19.3.1
- prettier 3.5.3 -> 3.9.10
- prettier-plugin-tailwindcss 0.6.12 -> 0.8.1
- remove unused @vercel/og (fixes satori audit finding)
- npm audit fix (zod, qs)

v4.0.5

- next.js update to 16.4.1

v4.0.4

- updated to next.js 16.4

v4.0.3

- next.js security update
- uninstalled npm and audit dependencies in package.json

v4.0.2

- added explicit locale={locale} to both SectionFive links.

v4.0.1

- added scrollToTopBeforeNavigation in SectionFive. Reason-> when hitting the timetable link in main route the timtable route loaded the footer not the top of the page

Upgrade to Next.js 16

- upgraded to v16.3.6
- when in timetable route the switch between languages conserves the current selected date.

v3.6.46

- when hovering over the timetable images in main route, now the logo gets displayed instead of the eye
- when hovering over the breadcrumb the logo animates

v3.6.45

- got rid of unnecessary favicons and favicon metadata in layout.tsx

v3.6.44

- EventModal: slide image preloading now uses next/image (same optimizer params as the visible image) instead of a raw Image() object, so preloaded images are actually cache hits on slide change

v3.6.43

- EventModal: once the first slide's image finishes loading, remaining slide images are preloaded in the background so they don't reload/flash on slide change

v3.6.42

- in SectionFour there is a config boolean noe configured in festival.ts which decides if the shop is know or not. depending of the boolean a button with contact us or a loink to shop is shown.

- esliint tw class suggestions modfied in Section components

v3.6.40

- audit fix

v3.6.39

- security patch update from next.js

v3.6.38

- Eloy Rojas Project added to dance performances

v3.6.37

- corrected texts for jessy and helen dance performances

v3.6.36

- now performances in Timetable active

v3.6.35

- modified legal page and added all necessary infos

v3.6.34

- modified Legal address
- modified names for salsa talk guests of club de baile
- modfied text in SectionTwo

v3.6.33

- audit fix : 0 vulnerabilities
- bigger text in subscription form

v3.6.32

- new latin jam image

v3.6.31

- src of chucho image modified

v3.6.30

- Workshops in Timeline now no Placeholder anymore

v3.6.29

- Location start in small letter

v3.6.28

- new timetable screenshots
- locations added to workshops and charlas

v3.6.27

- now danceArea can be changed in translation and it affects the display in the Timeline

v3.6.26

- added the possibility to add a location in the eventModal

v3.6.25

- slot bubbles now visibly more accurate with the actual time slot

v3.6.24

- in overlapping slots changed the position of the title and subtitle

v3.6.23

- adapted the rounded borders in general to rounded-xl

v3.6.22

- Now possble to display overlapping slots in timeline

v3.6.21

- instead of max 40 caracters in slot title, now 50 caracters

v3.6.20

- BeS Host DJs individuales added to slot
- for dance shows its only missing the "various" slide

v3.6.19

- updated Timetable Screenshots

v3.6.18

- removed bes-logo bg image in layout for (content) routes.
- added the logo in the particular pages instead.
- timetable route now has not bg image

v3.6.17

- Shows de baile prepared and now possible with slides.
  - missing content: various foto and text

v3.6.16

- download button for awareness concept pdf in SectionSix

v3.6.15

- added club de baile Workshop
- changed some rules how in Salsa-Talks

v3.6.14

- added "music-workshop" actType to createMusicWorkshop
- added "club de baile" to workshops
- the columns translation for music-workshops is now only Workshops
- Salsa Talk added:
  - El Barrio
  - Libro de Salsa
- new role: author and host
- new format in createTalk: book-presentation

v3.6.13

- removed in dance-area the panel option with all its connections

v3.6.12

- added the possibility to add a panel (conversatorio / Diskussionsrunde) as danceAreaType
- moved the baile consenso slot to Charlas Salseras and changed the title

v3.6.11

- Placeholder Latin Jam in music-workshop timeline
- new actType : jam implemented

v3.6.10

- collaborations and financed by sections have now svg for titles .
- red line on top of collaborations

v3.6.9

- more minor ui changes for Colaborations and Financed

v3.6.8

- Aviatrix material in Timetable done
- Colabs and Financed Section redesigned
- new Link in Linklist in Footer

v3.6.6

- added Colaborations section
- refactured Footer and import now Financed Section as component

v3.6.5

- added more Linnks in the Footer.
- financed logos are now links

v3.6.4

- In SectionOne the bes-section-1-bg.webp is now with Image Component

v3.6.3

- FestivalBanner.tsx adapted to optimize LCP for mobile

v3.6.2

- implemented image priotizing for faster image loading on mobile to optimize LCP for SectionOne and SectionFour

v3.6.1

- onw show / hide button in token input for list of subscribers

v3.6.0

- implemented a subscribe form for dance classes in the EventModal
  - db with integrated neon db from vercel
    - installed neondatabase/serverless (serverless sql)
  - implemented display list of subscribers in same form with.
    - only with token

v3.5.14

- no HomeOverlayModal

v3.5.13

- further adaption for iphone x max landscape

v3.5.11

- further adaption for iphone x max landscape

v3.5.10

- updated timetable link for friday

v3.5.9

- further adaption for iphone x max landscape

v3.5.8

- modified layouts for landscape view in SectionTwo

v3.5.7

- diferent animation in HomeImageModal

v3.5.6

- animation in HomeImageModal a bit shorter

v3.5.5

- somos and mangle interchanged in timetable

v3.5.4

- animation in HomeImageModal larger

v3.5.3

- less heavy animation for the gallerybar from lg on (not cascaded anymore)

v3.5.2

- animated HomeImageModal

v3.5.1

- lazy loading now only until md. from lg on no lazy loading.
- from lg on the images in the small gallery now gets animated

v3.5.0

- lazy loading for gallery images and merch gallery images

v3.4.3

- now with animated red cross for HomeImageModal

v3.4.2

- SectionOne alt Text for logo changed

v3.4.1

- new Text for Timetable explanation

v3.4.0

- new bg for Timetable Section (SectionFive)
- new hover colors for hovering over the timetable screenshots

v3.3.1

- Modal for home route with flyer

v3.3.0

- merge done:
- TIMETABLE ACTIVE
- TBA can display the title now
- uppercase for title in slots in timetable removed.
- uppercase in EventModal for name after "about" removed
- some names corrected

v3.2.1

- new screenshots for timetable preview
- unused images deleted

v3.2.0

- when loading the program route now loads the actual day and if none of the days is the actual day, loads friday

v3.1.0

- after merch
- for salsa-area we renamed type #workshop" to class and "charla-baile" to "workshop"

v3.0.8

- all slots set including TBA for the slots where not all infos are available

v3.0.7

- salsa-berlin.de in Links again

v3.0.6

- tba introduced for timeline in timelineConfig

v3.0.5

- creaton of workshopLeaderLabelDanceAreaWorkshop in EventModal to distinguish between "clase dirigidA por" and "taller dirigidO" por

v3.0.4

- Dance Workshops almost done, but missing presentaciones and talk baile consenso

v3.0.3

- Edna Martinez correction
- Skeleton for image loading in EventModal
- BeS Host Djs corrected
  v3.0.2

- Main Stage Program finished

v3.0.1

- Alafia con Iré done in timetable
- now danceshows for a live act have the addional word "show"

v3.0.0

- BeS Festival Vol. DESIGN
- first commit after merch
- new imgages and Logo for branding of Berlin en Salsa Festival Vol.2
- trailer added
- new Merch Sectionwith gallery
- financed by section in Footer
- old links removed in Links (Footer)
- new responsiveness overall
- trailer video

v2.7.8

- Data for Aviatrix Diablas Finas almost finished.
- hostedByLabel translation modified

v2.7.7

- Timetable: DJs input finish
- starting with Aviatrix

v2.7.6

- Timetable false

v2.7.5

- now description and bio attributes display in the EventModal : "sobre / über " and then the "name" attribute"
- new attribute descriptionColectivo in createAct

v2.7.4

- more texts and fotos converted for DJs

v2.7.3

- introduced third danceAreaActType called charlar-bailar -> correct name still must be defined.
- eventConversion now also uses dance-area instead of "workshop"
- LiveBanner now alos uses translation and differenciates between the danceAreaActType

v2.7.2

- images for mangle and son obrero added

v2.7.1

- created Cha Cha Cha workshop

v2.7.0

- the dance-workshops area is now dance-area. alls correspoing code is modified.
  - for createDanceAreea we implemented a attribute: danceAreaType: workshop | show
- texts for bandas and Djs continued to edit. still some missing

v2.6.2

- main Stage texts for acts inserted (bandas & DJs)

v2.6.1

- text for Somo updated

v2.6.0

- Countdownbanner now announces "program tba soon" when timetable disabled

v2.5.2

- Ela Text update

v2.5.1

- updated artists texts

v2.5.0

- now the es and de.json files are not organizing the acts by area and date anymore as this shall come from the timelineConfig.ts
- entered all texts for mainStage i have so far.

v2.4.5

- added a 0 at the date for german version

v2.4.4

- added padding in SectionOne

v2.4.3

- venue reveiled

v2.4.2

- more edits for main-stage

v2.4.1

- set up timeslots for main-stage, friday and saturday

v2.4.0

- first registrations for friday timetable

v2.3.1

- clickable "Apoyanos pidiendo tu camiseta" with link to email

v2.3.0

- weekdays in timetable are now selected regarding locale
- in Sectin5 the Screenshots are now also depending on locale

v2.2.16

- mainStage schedule for es and de updated including friday

v2.2.15

- moved timelineConfig.ts to new path

v2.2.14

- festival date now uses berlin time and uses it also in LiveBanner

v2.2.13

- tw class corrections
- Live Banner announcement now translated

merge: Remove deprecated timeline compatibility exports and refactor LiveBanner

v2.2.12

- New Links in LinkModal

v2.2.11

- added year to the date in Section 1

v2.2.10

- adjusted sizes for Section 4 under sm.

v2.2.9

- Added musicboard_logo_rgb.jpg to SectionFour between description2 and description3
- Set minimum width of 100px for musicboard logo in all responsive layouts
- Updated LinksModal image minimum width to 100px

v2.2.8

- corrected LinksModal error

v2.2.7

- corrected eslint errors for tailwind classes

v2.2.6

- LinksModal from Footer and EmailLinksModal adapted

v2.2.5

- german description text for voluntarios email modified: Helfer\*innen

v2.2.4

- spanish description text for volunteers email modified

v2.2.3

- Modal for Emails now has a X close

v2.2.2

- in mobile version the contact logos and text slightly bigger

v2.2.1

- text in email modal a tiny bit bigger

v2.2.0

- Email button opens now a modal with different Emails

v2.1.4

- added venueIsKnown boolean to festival.ts config file
- the venue name is now rendered depending on the boolean
- the map in SectinoSix is now also depending on the boolean
- venue map is now a component

v2.1.3

display countdown only when its loadad and otherwise show loading message

v2.1.2

Set new dates for Festival -> countdown Banner

v2.1.1

- Orquestas in gallery caputure is now with minor o

v2.1.0

- SectionTwo now has a Gallery

v2.0.5

- cookingFestival modified

v2.0.4 gallery-slider v0.3

- small hover adaptions

v2.0.4 gallery-slider v0.2

- Caption overlay feature added to gallery images
  - Desktop: Hover over image to see caption with smooth fade-in transition
  - Mobile: Info button to toggle caption overlay, closeable with X button
  - Bilingual support: Captions available in Spanish and German
  - Example captions provided for all 5 gallery images
  - Elegant gradient overlay with BES amber text on dark background

v2.0.4 gallery-slider v0.1

- slider integrated in SectionTwo
- images come from public folder / gallery and must be named: gallery-1.webp, etc.

v2.0.4

- Announcement in Section One instead of dates and location when Festival Date is set to past in config File..

v2.0.3

SectionThree visibility now also gets controlled in festival.ts

v2.0.2

- desctiption text in post Banner for mobile view a bit smaller again

v2.0.1

- desctiption text in post Banner for mobile view a bit bigger

v2.0.0

- complete refactor with internationalization using next-intl including metadata
- config file festival.ts with FESTIVAL_CONFIG.
  - set festival dates control and timetable Boolean:
    - in SectionOne which dates are displayed for the Festival
    - If SectionFive is displayed
    - if a Modal overlay is set over the timetable route
  - The Banner chooses automatically which banner model to show:
    - past
    - current shows
    - countdown

whats done in after-refactor-conditional-render-timeline

- implemented a bolloean flag in festival.ts which decided if SectionFive gets shown or if the timetabe route shows a modal or not

whats done in after-more-refactor-more-fixes

- date in Section One gets displayed according to the FESTIVAL_CONFIG

whats done in fixed-day-scalability-fix-show-also-in-section5

- show automatically the program link buttons in SectionFive depending on how many days are set.

whats done in fixes-after-refactor-and-event-day-scalability

- params now are also internationalized when clicking in the program links in SectionFive
-

whats done in fixes-after-refactor-plus-add-event-day-scalability2:

- i can add now more days to the festival and automatically timetables gets created

TIMETABLE_ARCHITECTURE_ANALYSIS
TIMETABLE_SCALABILITY_ANALYSIS

whats done in fixes-after-refactor-plus-add-event-day-scalability

What we removed:

❌ eventAdapter.ts (221 lines)
❌ NewEventModal.tsx (30 lines)
What we added:

✅ EventModal/eventConversion.ts (217 lines)
✅ Updated EventModal.tsx to accept TimetableEvent directly
✅ Simplified TimetableClient.tsx imports
Result:

Cleaner architecture ✅
Fewer files ✅
Same functionality ✅
Same UI/UX ✅

whats done in fixes-after-refactor:

- unified the workshop etc. files (not seperated anymore per day)
- remove start and endTime in eventData. set the time onyl in timelineConfig.

whats done in fixed-tt-live-banner-metadata-fix-breadcrumb-layout which is the start of fixes-after-refactor:

- full internationalization including metadata implemented
- the routes now have a folder and share a layout.tsx with breadcrump, header and footer
- whats's done:

v1.4.1

- Footer refactured with linklist for footer links

v1.4.0

- Major refactor: new banner system with reusable components and three scenarios
- Cleaned up unused components and folders

v1.3.8

- resized the text-size of the ThankYouBanner text

v1.3.7

- Replaced ComingSoonBanner with ThankYouBanner after the festival
- Added custom thank you messages in both Spanish and German versions
- Maintained animated design elements for visual consistency

v1.3.6

- updated ComingSoonBanner showing program after countdown

v1.3.5

- Talk of Matti Steinitz deleted
- added host for Salsanco talk

v1.3.4

- Paypal link modified

v1.3.3

- adapted again imgage in breadcrump depending on screen size

v1.3.2

- Added "The Berliner" article link to the LinksModal
- Added Rausgegangen event link to the LinksModal

v1.3.1

- now the close Button in ComingSoonBanner says "Close" in spanish and german version

v1.3.0

- now implemented a dark overlay when banner is visible due to new context file

v1.2.7

- Added loading.tsx files to all routes for better user experience
  - Created loading components with animated Berlin En Salsa logo
  - Added progress bar animation for visual feedback
  - Implemented language-specific loading text (Spanish "Cargando..." and German "Wird geladen...")
  - Added responsive design for all screen sizes
  - Complete coverage for all routes including Spanish and German pages (main routes, timetable, legal, privacy, impressum, datenschutz)
- added general not-found.tsx and error.tsx

v1.2.6

- image uploaded for sarah balzat and inserted for Charlas slot

v1.2.5

- correct src of image for lei-ayna in Main Stage

v1.2.4

- image size of bes logo increased in breadcramp

v1.2.3

- deleted programButton and ProgramDownloadModal

v1.2.2

- updated images for Guillermo and Angel

v1.2.1

- SectionSix now has simplier animation

v1.2.0

- Created a new SectionFive which is now a Timetable Section
  - images are screenshots from the interactive timetable
- Former SectionFive (Contact) is now SectionSix.
- added some animations to SectionTwo, Three and Six
- now the scrollbar in SectionFour doesnt appear when the Shirts are flying in
- programDownload Button hidden
- now with Suspense for the searchParams issue

v1.1.2

- corrected timeslots

v1.1.1

- Guille and Angel changed slots
- correction of missed out empty slots in timeline

v 1.1.0

- interactive Program is now implemented

v 1.0.15

- new program

v 1.0.14

- THF Link added

v 1.0.13

- Added "Links" section to Footer
  - Implemented modal popup for external links
  - Added two external links (salsa-berlin.de and Berlin En Salsa Documentary)
  - Responsive design with two-row layout on mobile and one-row on desktop
  - Links modal accessible in both Spanish and German versions

v 1.0.12

- Adapted height for form to prevent layout shifts when toggling privacy checkbox

v 1.0.11

- Map included in SectionFive
  - Links are now not included in Form
  - Footer is now an own component

v 1.0.10

- updated Program for download

v 1.0.9

- updated Privacy for the new font
- corrected title for german SectionOne title under the main logo (19. und 20. Jui)
- SectionTwo corrected double "und" in german version

v 1.0.8

- Changed the Font
  - deleted all adobe new spirit font imports and usage of that in the website.
  - now using Instrument Serif

v 1.0.7

- Updated program images in download modals:
  - Changed image file format from JPEG to PNG for better quality
  - Updated file paths to use new naming convention (program-sabado.png, program-domingo.png)
  - Updated download attributes and MIME types to match new PNG format
- Improved icon display in buttons and modals:
  - ProgramButton and GermanProgramButton now show:
    - Download icon on desktop (sm+) with rotation animation on hover
    - Program sheet icon on mobile (below sm) with pulse animation on hover
  - Download Modal buttons always show download icons with bounce animation for consistency
  - Maintained consistent UI/UX across Spanish and German versions
- Download button is now visible again

  1.0.6

- New images for Program to download
- Donwloadbutton not hidden anymore

v 1.0.5

- download button is now hidden
- Enhanced UI/UX of ComingSoonBanner in both languages:
  - Repositioned close button to bottom-right for improved mobile accessibility
  - Adjusted close button size on mobile devices for better touch targets
  - Improved spacing between title text and countdown elements
  - Enhanced vertical alignment of countdown elements on desktop displays
  - Added proper vertical centering for better visual balance
  - Improved responsive layout for all screen sizes
  - Maintained consistent design across Spanish and German versions

v 1.0.4

- Fixed download functionality by adding MIME type to ensure proper filename preservation
- Set clear descriptive filenames for downloaded program images

v 1.0.3

- Retouched the design of the tabs in downloadModal for clearer active state indication
- Improved tab navigation with visual indicators for active tab selection

v 1.0.2

- Moved countdown to ComingSoonBanner with animated close button and enhanced visibility
- Updated ComingSoonBanner in both Spanish and German to show days, hours, minutes, and seconds
- Created new ProgramDownloadModal allowing users to download festival program images
- Added tab navigation in download modal to toggle between Saturday and Sunday program
- Replaced ProgramButton functionality to open download modal instead of teaser
- Added animated download buttons with visual feedback for better user experience
- Implemented pulsing background effect on ProgramButton for increased visibility
- Fixed UI issues to prevent language button from being obscured
- Maintained full bilingual support with identical features in Spanish and German
- Improved mobile responsiveness across all new components

v 1.0.1

- Added fly-in animation effect for date/location text in both Spanish and German versions of SectionOne
- Converted both SectionOne components to client components
- Implemented Framer Motion for smooth animations
- Added spring physics for more natural movement
- Trigger animations when components enter viewport
- Consistent animation experience across language versions
- Implemented also animation for the T-shirts in SectionFive

v 1.0.0

- release version (same as 0.1.47).
- website is now launched and online

v 0.1.47

- added overflow-y-auto
- corrected dimensions for bes logo in ProgramTeaser and ComingSoonBanner

v 0.1.46

- added <h2> for each Section

v 0.1.45

- added phone number to legal and privacy
- modified 16 DJs to 20 DJs
- added h1 only fro screen reader
- modified keywords in layout.tsx

v 0.1.44

- SectionFive is now fully responsive
  - Title image, social media icons, and text scale based on available height
  - All elements adapt to the viewport height using clamp() for proper scaling

v 0.1.43

- Images selection now depends of screensize in SectionThree
  - for under sm and from xl on we have one image
  - for sm, md and lg we have another image

v 0.1.42

- SectionFour is now fully responsive

v 0.1.41

- SectionThree is now fully responsive

v 0.1.40

- SectionTwo is now fully responsive

v 0.1.39

- SeectionOne is now fully responsive

v 0.1.38

- rest of missing section titles implemented

v 0.1.37

- spanisch titles replaced with the german titles

v 0.1.36

- corrected path for opengraph image in page.tsx

v 0.1.35

- set in the layout.tsx regarding the const baseUrl = process.env.NEXT_PUBLIC_BASE_URL || "http://localhost:3000";
- created the variable in .env

v 0.1.34

- Updated social media sharing images:
  - Using static opengraph-image.png and twitter-image.png (1200x630px) in the public folder
  - Removed dynamic OG image generation files
  - Updated metadata in both language layouts to reference the new images
  - Fixed WhatsApp and social media preview to only show the logo image
  - Removed PWA support:
  - Deleted site.webmanifest file
  - Removed web-app-manifest icon files
  - Simplified the website to focus on core functionality

v 0.1.33

- corrected text in german SectionOne

v 0.1.32

- adjusted description in german and spanish page.tsx

v 0.1.31

- in SectionThree the image is now chosen depending on the screen size

v 0.1.30

- better error Handling for From submitting in actions.ts
  - more checks
  - better answers
  - console.log removed
- Hero.tsx removed as it was from a very first version

v 0.1.29

- adpated SectionTwo and SectionThree: When there is only one image in the array "image" then the images are dsplayed as normal image and if there are multiple the images are displayed in a carousel

v 0.1.28

- swapped the order of image 3 and 4 in SectionThree

v 0.1.27

- repared robots.ts
- deleted robots.txt

v 0.1.26

- added new images to carousels in SectionTwo and SectionThree

v 0.1.25

- Removed unused Geist and Geist_Mono fonts from both layouts
- Simplified body class in layout files
- Removed unused font CSS variables from globals.css
- Reduced bundle size by removing unnecessary font imports
- Added comprehensive favicon setup for multiple platforms
- Updated metadata to include various favicon sizes
- Created detailed favicon setup guide
- Added support for Android, iOS, and standard browser favicons
- Improved website branding with consistent favicon across all platforms
- Added fallback static OpenGraph and Twitter card images in public folder
- Installed @vercel/og package for dynamic image generation
- Fixed 404 errors for social media preview images
- Simplified dynamic image generation code for better compatibility
- Added hybrid approach with both dynamic and static image options
- Added dynamically generated OpenGraph images for social media sharing
- Created Twitter card images for better visibility on Twitter
- Implemented separate images for Spanish and German versions
- Used site branding colors and elements for visual consistency
- Optimized image generation with Next.js Edge Runtime
- Added auto-generated sitemap.xml for better search engine indexing
- Created robots.txt file to guide search engine crawlers
- Properly linked sitemap in robots.txt for improved SEO
- Configured all routes with appropriate priority and change frequency
- Fixed title format to consistently use "Berlin En Salsa | Page Name" pattern
- Corrected metadata for all pages including Spanish Privacidad and German Datenschutz pages
- Updated site logo reference to Berlin-en-Salsa-Logo.png
- Fixed duplicate Berlin En Salsa in page titles
- Added missing metadata for Privacidad page
- Implemented comprehensive SEO optimization across the site
- Added dynamic title templates for consistent page titles
- Added OpenGraph and Twitter card metadata for better social media sharing
- Implemented proper canonical URLs and language alternates for multilingual SEO
- Added page-specific metadata for homepage, legal, and impressum pages
- Enhanced descriptions with more detailed, keyword-rich content
- Added complete robots directives to improve search engine crawling

v 0.1.24

- new Image for carousel in SectionThree

v 0.1.23

- changed image-section-2.webp

v 0.1.22

- In SectionTwo adapted the german text

v 0.1.21

- Updated German program teaser descriptions to match improved Spanish versions
- Improved text for dance and music workshops in German version for better engagement
- Modified culture icon logic to use the disco SVG image instead of emoji

v 0.1.20

- talleres musicales now is called talleres de musica

v 0.1.19

- Disabled automatic pop-up of program modal for both Spanish and German versions
- Program modal now only appears when the program button is clicked
- ProgramButton now appears after 2 sec.

v 0.1.18

- Changed image galleries in Sections Two and Three to use tap/click interaction instead of swipe
- Removed "Desliza" announcement from image galleries
- Simplified user interaction for better user experience

v 0.1.17

- Improved language switcher scroll behavior with better performance and reliability
- Enhanced language switcher UI with better visibility and smoother transitions
- Fixed issue where language switcher wasn't reliably hiding on scroll

v 0.1.16

- Added touch swipe support for image galleries in Sections Two and Three on mobile devices (only spanish)
- Fixed language switcher hide/show on scroll functionality for mobile devices

v 0.1.15

- Language switcher now hides when scrolling down and reappears when scrolling up on mobile devices

v 0.1.14

- Announcement Banner and Modal and program button implemented for both languages

v 0.1.13

- paypal added to the footer

v 0.1.12

- german version included and triggered via button
- corrected desctiption in spanish Layout:
- deutscher Datenschutz
- spanisch modified
- breadcrump now with logo instead of home text

v 0.1.11

- corrected quotes in privay to get rid of the eslint errors

v 0.1.10

- privacy is now up to date.
- actions.ts is now dealing with double opt in for newsletter
- form has now mentions of US data storage and indicates that a email has been sent instead of successfull subscribed

v 0.1.9

- Form and impressum is now in spanish

v 0.1.8

- bg in impressum now has the logo in the bg with little opacity

v 0.1.7

- updated the spotify link to the actual profile

v 0.1.6

- in SectionFour: changed the svg under the <p> to apoyanos ...

v 0.1.5

- Footer added a bit of pb in mobile view
- the Form has less height in sma sm and md also everything more compact in sm and md.

v 0.1.4

- adapted red colors for the svg
- added carousel in SectionTwo and SectionThree

v 0.1.3

- adapted margins of SectionFour.tsx in mobile view

v 0.1.3

- mb footer in mobile view
- mb footer image in mobile view
- changed all h-dvh to h-svh

v 0.1.3

- first commit of Andres Layout
