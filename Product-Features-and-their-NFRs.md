### Contents
1. [Tools](#tools)
   1. [Calorie Calculator](#calorie-calculator)
   2. [Calorie Tracker](#calorie-tracker)
   3. [BMI Calculator](#bmi-calculator)
   4. [BMR Calculator](#bmr-calculator)
   5. [TDEE Calculator](#tdee-calculator)
   6. [Body Part Circumference Logger](#body-part-circumference-logger)
2. [Login Form](#login-form)
3. [User Profile](#user-profile)
4. [Articles](#articles)
5. [Home Screen](#home-screen)
6. [General](#general)
7. [Misc](#misc)

---
<a name="tools"></a>
**TOOLS**

<a name="calorie-calculator"></a>
Calorie calculator:

Features:

- Computes calories of foods given the quantities of fats, carbs and protein of a food
- The user can either insert the food themselves _or search it in the food database_ (?)
- Gives a Nutri-Score label for your food

NFR:

- Supports both metric and imperial units (**Adaptability)**
- Computes calories in under 100ms (**Response time)**
- Tells the user the formulas used (**Documentation)**
- Shows the user how the inputted values change the total calories formula by using a weighted sum with different colors (**Transparency, Usability)**
- Gives the user the choice to save a food item in a history list ( **Data retention** )
- _The food database should query the_ [_main database_](https://calorii.oneden.com/) _for updates once a week __(**Data integrity**)__ (?)_

---

<a name="calorie-tracker"></a>
_Calorie tracker__: (? please)_

Features:

- Keeps track of calories eaten at a meal by inserting the foods eaten using the calorie computer
- Users can choose what type of meal did they eat (breakfast, supper, dinner, snack etc.)
- Users can do CRUD operations on the foods they ate at any date
- _Users can receive a meal score_ (?)

NFR:

- The interface should be clear, respect the site's color palette and tell the user what it does (**Usability, Readability, Effectiveness)**
- Data should be logged and tied to the user's profile (**Data retention)**
- Data should be accessible only to whomever the user wants. It could be either public, friends or private (**Privacy)**
- Searching for items should be done via a text box that isn't case sensitive _and supports some edit distance to account for typos_ (?) (**Quality, Efficiency)**
- _The meal score should account for macro distribution, vitamins, minerals and calorie intake (for now, we'll abide by_ [_this_](https://www.livestrong.com/article/440135-recommended-calorie-intake-for-one-meal/) _regarding kcals)_ (?) (**Compliance)**
- _The score could be either a grade (A, B, C etc.) or a number from 0 to 100. Scores could be displayed on an user's profile._ (?)

---
<a name="bmi-calculator"></a>
BMI (Body Mass Index) Calculator

Features:

- Computes BMI
- _If BMI is outside the optimal interval, it asks the user if they want to compute their TDEE in order to modify their caloric intake_ (?)

NFR:

- The BMI should be implemented using [this article](https://en.wikipedia.org/wiki/Body_mass_index) as reference and should support both metric and imperial units (**Compliance)**
- Users should be informed on what scaling system they use by adapting the interface (**Usability, Readability)**
- Users should be informed on how BMI is computed and what it means (**Documentation, Transparency)**
- The resulting value should be represented by a clear and concise way to the user (**Usability)**
- The resulting value can be cached in the user's memory ([**Eficiănci**](https://i.insider.com/601448566dfbe10018e00c5d?width=700&format=jpeg&auto=webp)**)**

---
<a name="bmr-calculator"></a>
BMR (Basal Metabolic Rate) Calculator

Features:

- Computes BMR
- Can be linked to the user's profile if they choose to do so

NFR:

- Uses Harris-Benedict Equation, the Mifflin-St Jeor Equation, Schofield's Equation, Katch-McArdle Formula
- Use [this calculator](https://www.calculator.net/bmr-calculator.html) as reference
- Clearly informs the user what these formulas are how they are computed

---
<a name="tdee-calculator"></a>
TDEE (Total Daily Energy Expenditure) Calculator

Features:

- Computes the TDEE
- Suggests the user how a deficit/increase of calorie intake would look based on the computed TDEE to match their health goals.
- Users should be informed how long it would take for them to lose/put on weight based on changing their intake.
- Computes the caloric distributions of macronutrients for different preset diets _and recommends the user a couple of foods for each one_ (?)
- _Users can make their own diet presets and save them_ (?)

NFR:

- TDEE should use BMR, PAL (Physical Activity Factor) and TEF (Thermic effect of food) for computation. It can either let the user insert the data or get it from their profile (**Robustness, Efficiency)**
- Suggestions for caloric deficits/increases should be computed by subtracting/adding 500 kcals from the TDEE value.
- Users can compute different caloric distributions by dragging one of three sliders (fats, carbs, proteins) and it would modify a pie chart with percentages and calories on it **(Usability)**
- Diet presets should include Keto, Low-Carb, Zone, Paleo, High-Protein, Mediterranean (and others if needed.) (**I'm out of tags send help)**
- _Food recommendations should be done by either AI or by suggesting the user a preset made by the devs or forwarding them to other resources (videos, articles, books etc.)_ (?) **(I don't even know how to even begin looking for a label for this one, maybe it's due to sleep deprivation tho)**

---
<a name="body-part-circumference-logger"></a>
Body part circumference Logger

Features:

- Logs body part measurements to an user's profile.
- _Users can choose if the data should be public or not_ (?)
- Users should be provided a muscle map of the body and get detailed ones for specific muscle regions (where possible/necessary)
- _Users can set goals from size(_?)

NFR:

- Users can choose to enter and then display their data in either metric or imperial units (**Adaptability, Accessibility)**
- Users can insert data by either searching for the body part from a list _or__by clicking on the desired part on a human image_ (?) (**Usability, especially the latter part)**
- _Data could be displayed on a human muscle map. It could be by either displaying numbers or coloring the muscles with different intensities (this second idea depends a lot on the person's frame, weight and other factors)_ (?)

---
<a name="login-form"></a>
**Login form**

Features:

- Asks the user for an username/email and a password
- Provides a **show password** button
- Provides a **remember me** button
- Has a "Don't have an account yet? Sign up here!" hyperlink
- _Sign ups can be done via linking to a Google/Facebook/Instagram etc. account (?)_

NFR:

- Data should be stored securely in a database
- _Data should be encrypted (?)_
- The app interface should acknowledge you logged in successfully or tell you that you inserted your data wrongly (don't tell the user which; it can help attackers get more data to break into a user's account)
- The interface should be clean and easy to use

---
<a name="user-profile"></a>
**User profile**

Features:
- Has the following sections:

1. Data about the person: _status (shown with an emoji), profile picture_ (?), first/second name, place of birth, birthday, hobbies, a description about themselves, account's birthday _etc._ (?)
2. Their Health and Fitness data
3. _Bookmarked articles_ (?)
4. _Comments posted (?)_

- Displays the body data in various ways, including graphs (_which can be minimized_ (?). _You can change the graph type used with other compatible ones (histogram, pie chart etc)_ (?)) across different time frames (which can be chosen by the user)
- _Users can see your friends list_ (?)
- _Users can see the articles and comments they made_ (?)

NFR:

- User profile should be sectioned, and allow the user to navigate through the data easily
- _Bookmarks/Comments should be filtered by tags/categories (?)_
- Health and Fitness data shouldn't be clustered. They should also be separated into sections
- User's created articles should be listed separately and filtered/sorted by various criteria

---

<a name="articles"></a>
**Articles**

Features:

- Authors have a text toolbar to edit their articles
- _Authors should have a preview button for their articles_ (?)
- Can receive reactions to give feedback to the creator
- Every user can post articles, _but trainers/moderators/admins can choose to post them with "higher priority"_ (?)
- Support CRUD operations
- Authors should be able to do all CRUD operations, moderators/admins should be able to read/delete the articles and readers should be able to read them
- Can be bookmarked by users
- Can receive comments from users
- Are presented on an **Articles** page
- _Can be sorted/filtered (?)_

NFR:

- Reactions are expressed by emojis
- _Articles with higher priority should be indicated on the __**Articles**__ page by displaying them differently (by adding some contour to them) (?)_
- CRUD operations should be basic, easy to use, and available to the authorized users

---

<a name="home-screen"></a>
**Home Screen**

Features **:**

- Provides a description for the app (it's goal and purpose)
- Ask the user if they want to take a test so that the app can help them reach their health goals
- Asks the user if they want to login or sign up if they haven't yet

NFR:

- The test should ask simple questions and give the user a direction to follow
- The login button should be clearly visible and catch the attention of already existing users

---

**General**

Features:

- Provides a navbar with the most important pages (articles, tools, user profile, login)
- Navbar changes depending on the user's login status (has a login button if the user isn't logged in or a logout button otherwise)
- _By pressing a certain combination of button or by searching for a specific sentence (WIP), the user can trigger a game of snake that has a public leaderboard (va rog)_
- _Users can get achievements by getting to specific milestones. These are quantified by badges on their profile_ (?)

NFR:

- Users should be able to access the source code 🎉 (**Open source)**
- Users can choose to display specific data to what audience they want (publicly, friends, specific people, no one) (**Data privacy)**
- Devs should use [Bootstrap](https://getbootstrap.com/), mostly, for icons
- Site paths should be clear and use intuitive names


<a name="misc"></a>
Misc
1. (?) refers to features/nfrs we can't promise to deliver, but we surely thought of implementing, going beyond our user stories