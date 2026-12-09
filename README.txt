SKYY2K PC Repairs - website source

How to view it
  Double-click index.html, or open the folder in a code editor.
  To preview with a local server: python3 -m http.server 3000

Pages
  index.html            home
  services.html         all services and prices
  data-recovery.html    data recovery
  repairs.html          laptop and PC repairs
  windows-office.html   Windows and Office installs
  about.html            about
  contact.html          contact and quote form

Assets
  assets/styles.css     all styling - colours are at the top under :root
  assets/main.js        mobile menu, footer year, quote form
  assets/logo-mark.svg  the S mark in the header and footer
  assets/favicon.svg    browser tab icon

Brand colours (from your logo)
  deep violet   #3c1580   buttons and dark bands
  violet        #6d28d9   links and the "2K"
  gradient      #3c1580 -> #5b21b6 -> #7c3aed   call bands, step numbers
  near-black    #171226   text
  lilac         #f8f4fe   light section tints

Editing
  Search any page for [[ - every amber block is a fact still to be filled in.
  Prices and wording are plain text. Change them where they sit.

Swapping in your own logo
  Save your logo as assets/logo-mark.svg (or .png) and change the src in the
  header and footer of each page. Replace assets/favicon.svg for the tab.

Note
  The quote form on contact.html does not send anything yet. It shows a
  message that tells the visitor to use WhatsApp or phone instead.
