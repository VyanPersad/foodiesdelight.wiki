Due to the Foodielicious Blog theme being a child theme of Customizable Blogily, some of the core PHP files were shared between the two themes. The important files shared were namely: functions.php, page.php, sidebar.php, searchform.php, and search.php.
Queries
Hypertext Assassin’s used multiple queries to offer the following functionalities to the website and by extension, its users. These queries covered:
Front-page.php:

* Displaying a list of the three most recently posted posts on the website and sidebar

* Displaying a random recipe for users when they interact with a button on the sidebar

* Displaying a featured podcast episode where chefs and/or users are cooking a recipe on the website

* Displaying a banner for the consulting chefs with active links to their introduction pages.

All pages:

* Displaying custom post types and default post types together

* Displaying all posts that are present in specified categories

* Displaying specific posts with categories and time in mind

## Query Breakdown

Display Chefs Query (located in front-page.php):
This query displays a banner of chefs who contribute towards Trinibites. Their profile information is displayed dynamically. Hence, their profile images are obtained using ‘the_post_thumbnail()’ and their names are provided below their image using ‘get_the_title()’. These names are also used to link the front-page.php to the respective chef description using ‘get_permalink()’.

Recent Posts Query (located in front-page.php):
The query above displayed the most recent post from the post type of podcast. As it was the most recent it only needed to display one and is in descending order as in the latest first. As it is only needed to get the ser’s attention the title is placed in tags to make it larger, and the video is fetched with the the_content() function.

Display Recent Posts Short Code Query (located in foodielicious-blog/functions.php):
This query is used to add the shortcode ‘[list_posts]’ to the sidebar widget in WordPress. It selects all post types regardless of if they are custom or default and displays the three recent posts on Trinibites. The query dynamically checks each post type and returns it. If no recent posts are present, the query outputs a prompt for the user’s knowledge.

Display Random Recipe Post Short Code Query (located in foodielicious-blog/functions.php):
This query is used to add the shortcode ‘[rand_recipe]’ to the sidebar widget in WordPress. This allows the user to randomly get a recipe post every time they interact with the button on the sidebar. It was implemented as a feature to encourage user interaction on the website. The query checks all recipe posts and returns a random post to the user. It located is in the sidebar for landing page of the website.

Display All Post Categories and Tags Query (located in foodielicious-blog/functions.php):
This query is responsible for displaying all custom and default posts together in their shared categories and/or tags when clicked by the user. It checks the inputted post types and adds in taxonomies for each post type’s category and tag fields. It retrieves these fields from the post’s slug and retrieves the posts for the user in descending order with a limit of three per page.

Sort Posts Query (located in customizable-blogily/functions.php)
This query dynamically sorts all posts in ascending order by its title using if statements. It returns the sorted post type for both custom and default posts to the user for all archive, category, and tag pages.

## User Roles
User Roles were broken down into four types:

* Executive Chef: Full administrative role for Trinibites. Users with this role can manage or co-manage the website and have full access to CRUD operations.

* Sous Chef: Roles assigned to chefs or socially well-known users. These users are a step below the Executive Chef role, the only difference being that they cannot interfere with the websites CRUD operations.

* Line Cook: Moderators for forums, posts, and comments. They can also delete users if need be and hide or delete posts.

* Dishwasher: The role assigned to normal users. They can interact with posts and upload and edit their own post. They cannot delete other users' posts, comments, or forums.

### User Accounts and Passwords

* Original Admin (Executive Chef)
* * user: username
* * pass: password

* Editor (Line Cook)
* * email: shirleyj@gmail.com
* * password: shirlyi$cool1

* Author (Sous Chef)
* * email: therealsuni@gmail.com
* * password: sunitaU$shi3

* Blogger (Dishwasher)
* * email: pc123@gmail.com
* * password: pbjisnice24

* Admin (Executive Chef)
* * email: tctheman@hotmail.com
* * password: $uper$ecret15

## Search
Search is enabled within the sidebar of the website. It is done by configuring the sidebar.php file however the actual search widget is enabled via the WordPress admin menu.

## Plugins Used

* Members

* Advanced Custom Field

* Superb Social Share and Buttons

* Bbpress

* Hover effects

* All in one wpmigration

* Post type archive descriptions

