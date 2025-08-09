<header>: This semantically groups the introductory content of the page, which typically includes the logo, main navigation, and sometimes utility links (like login/signup).

   <div class="logo">: Holds your site's brand/logo. It's common for this to be a link back to the homepage.

   <nav aria-label="Main Website Navigation">: This is where the core navigation lives.

     aria-label: Crucial for accessibility. Since this is the primary navigation, labelling it helps screen reader users understand its purpose, especially if there are other nav elements on the page (e.g., in the footer).

     <ul> and <li><a>: The standard and most accessible way to create a list of links.

   <div class="user-actions">: This is a common pattern for "utility" links that are often styled as buttons, like "Log In" or "Sign Up". While these could be inside the <nav> if they are considered part of the main navigation, often they are visually distinct and serve a different immediate purpose. I've kept them separate here to illustrate the "header buttons" concept for different types of links.

   CSS for "Button" Appearance:

     nav a styling: The CSS targets the <a> tags within the nav and applies padding, border-radius, and background-color on hover to make them look like interactive buttons.

     .button and .button.primary classes: These are applied to the "Log In" and "Sign Up" links to give them a more pronounced button style, with a distinct primary action button.

     display: flex; on header and nav ul: Flexbox is used extensively to arrange the logo, navigation, and user actions horizontally and to space them out effectively.

     justify-content: space-between; on header: This pushes the logo to the left, the nav to the center, and the user actions to the right (or creates even space between them if there are only two main items).

     align-items: center; on header: This ensures everything in the header is vertically centered.

This setup provides a clean, semantic, and visually appealing header with navigation elements that function and appear like interactive buttons.
