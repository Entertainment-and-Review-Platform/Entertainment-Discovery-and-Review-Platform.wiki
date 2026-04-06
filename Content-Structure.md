## Content Structure

The website is structured using a combination of custom post types, hierarchical pages, and dynamic content relationships to organize and present entertainment content efficiently.

### Custom Post Types

The system implements three primary custom post types:

- Shows/Movies  
  Stores entertainment content including TV shows, anime, and movies. Each entry includes structured fields such as genre, release year, content type, and external links (e.g., watch or trailer links).

- Reviews  
  Contains user-generated and curated reviews. Each review is linked to a specific show or movie through a relational custom field, allowing users to view relevant feedback directly from the associated content.

- Quizzes  
  Provides interactive content for users. Each quiz includes structured fields such as questions, answer options, result outputs, and associated recommended content.

---

### Content Relationships

The platform uses relational fields to connect different types of content:

- Reviews are linked to Shows/Movies  
- Quizzes can recommend specific Shows/Movies based on user interaction  

These relationships allow for dynamic content display and improve the overall user experience by presenting relevant information contextually.

---

### Page Structure

The website follows a hierarchical page structure to organize content:

- Home  
- Discover  
  - Shows  
  - Reviews  
  - Quizzes  

This structure allows users to easily navigate between different types of content while maintaining a clear and organized layout.

---

### Navigation and Presentation

To enhance usability and content accessibility, the system includes:

- Dynamic navigation menus for structured access to pages  
- Breadcrumbs to indicate user location within the site hierarchy  
- Pagination to manage large volumes of content  
- Card-based layouts for clean and consistent content presentation  

---

### Content Organization Strategy

Content is organized to support both browsing and interaction:

- Users can explore content through categorized listings  
- Related content is displayed dynamically using custom queries  
- Interactive elements such as quizzes enhance engagement  

This structured approach ensures the platform remains scalable, user-friendly, and aligned with modern WordPress development practices.
