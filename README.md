# Think in Boxes: Booking.com Homepage Layout Analysis

This assignment breaks down the homepage of [Booking.com](https://www.booking.com) into blocks, the same way you would plan a complex layout before coding it.

**Sketch:** [think-in-boxes.pdf](./think-in-boxes.pdf)

**Color key used in the sketch:**
- **Red:** big blocks (major sections)
- **Yellow:** sub-sections inside each big block
- **Blue:** smaller elements (links, buttons, columns)

---

## 1. Major Sections

1. Header
2. Hero and search area
3. Offers and property types
4. Trending destinations
5. Explore Philippines and trip planner
6. Ski and beach trip inspiration
7. Deals for the weekend
8. Homes guests love
9. Footer

---

## 2. Breakdown of Each Section

| Big block | Sub-sections and elements |
|---|---|
| **Header** | Top bar (Booking.com logo, currency PHP, flag/language, help icon, "List your property," Register and Sign in buttons); navigation tabs (Stays, Flights, Car rental, Activities, Airport taxis) |
| **Hero and search** | "In partnership with msn" banner; "Find your next stay" headline banner; search bar (destination, dates, occupancy, Search button, "I'm traveling for work" checkbox); "Why Booking.com?" with four info cards |
| **Offers and property types** | "Offers" heading; two promo cards (Late Escape Deal, Early 2027 Deals), each with text, button and image; "Property types unique to Baguio" heading; image carousel (Transient houses, Forest homes, Loft apartments, Hill homestays) |
| **Trending destinations** | Section heading; large two-image row (Manila, Cebu City); three-image row (Tokyo, Baguio, Tagaytay) |
| **Explore Philippines and trip planner** | "Explore Philippines" heading and destination carousel; "Quick and easy trip planner" heading; category tabs (Historical Expeditions, Food & Cooking, etc.); destination carousel with distances |
| **Ski and beach trips** | "Looking for a ski trip?" heading and carousel; "Looking for a beach trip?" heading and carousel |
| **Deals for the weekend** | Heading and date subtitle; property cards (photo, heart icon, Genius badge, name, location, rating, price) |
| **Homes guests love** | Heading with "Discover homes" link; property cards (photo, name, location, rating, "Starting from" price) |
| **Footer** | "Travel more, spend less" heading; Genius sign-in banner; top link strip (Countries, Regions, Cities, etc.); five link columns (Support, Discover, Terms and settings, Partners, About); currency selector; copyright line and partner brand logos (Booking.com, priceline, KAYAK, agoda, OpenTable) |

---

## 3. Explanation of My Process

For this assignment, I analyzed the homepage of Booking.com. I started by scrolling through the whole page without looking at any details, just to find where the content visibly changed. Most of the page is a vertical stack of full-width horizontal bands, so I marked each of those as a big block (the red boxes). That gave me nine major sections: the header, the hero and search area, the offers and property types, the trending destinations, the Explore Philippines and trip planner, the ski and beach trips, the weekend deals, the homes guests love, and the footer.

Next, I went through each big block and asked what it was made of. I outlined these smaller pieces in yellow, and I outlined the smallest elements in blue. For example, the header splits into a top bar and a navigation tab row. The hero holds the search bar, which itself is made of a destination field, a date picker, an occupancy selector and a Search button. Many sections repeat the same pattern of a heading with a subtitle followed by a row or carousel of cards. Spotting that repetition was the most useful part of the exercise, because it means one reusable card component could cover the weekend deals, the homes section and the destination carousels.

Breaking the page down this way makes the coding side much less intimidating. Instead of facing one huge page, I can build it block by block: a header with flexbox, a hero with a grid for the search bar, repeated card components for the carousels, and a footer with a five-column grid. I would also start from the outermost blocks and move inward, so I can check that the overall structure works before adding details like images, icons and prices.
