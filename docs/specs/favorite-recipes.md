# Saving Favorite Recipes

## Purpose

Allow a MealMate user to mark demo recipes as favorites and review the
saved favorites on a dedicated Favorite Recipes page. The feature supports
the current Status 1 front-end stage with demo data and browser-local
persistence.

The users are people browsing or viewing recipes and organizing a personal
set of preferred meals. The interface text is in English and follows the
project's dark green, sage green, light green, cream and white visual style.

## Behavior

- The application provides a visible Favorites navigation action that opens
  the Favorite Recipes page.
- The Favorite Recipes page shows only recipes that the user has marked as
  favorite.
- Recipe cards in the Recipe Collection and Favorite Recipes pages show a
  favorite control, such as a heart icon.
- The recipe detail page shows the same favorite control and identifies
  whether the recipe is currently saved or not.
- When the user activates the favorite control for a recipe that is not
  favorite, the control changes to its saved state and the recipe becomes
  available on the Favorite Recipes page.
- When the user activates the favorite control for a recipe that is already
  favorite, the control changes to its unsaved state and the recipe is
  removed from the Favorite Recipes page.
- Removing a recipe from favorites from the Favorite Recipes page does not
  remove or change the recipe in the Recipe Collection.
- The Favorite Recipes page provides an empty state when no recipes are
  saved. The empty state explains that there are no favorite recipes and
  provides a visible action to open the Recipe Collection.
- The Favorite Recipes page provides a search field that filters saved
  recipes by recipe name.
- When no saved recipe name matches the search text, the application shows
  a clear no-results state.
- Clearing the search field restores the full list of saved recipes.
- Recipe cards remain usable and visually readable on desktop and mobile
  screen sizes.
- The application saves favorite recipe IDs in browser localStorage after
  each favorite-state change.
- After a page refresh, the application restores the saved favorite state
  from browser localStorage.
- If localStorage is unavailable or contains invalid data, the application
  loads the demo favorite state as a fallback without preventing the page
  from opening.
- The application provides a visible way to restore demo data. Restoring
  demo data replaces the current locally stored favorite recipe IDs with
  the original demo favorites.
- Opening Recipe Details or adding the recipe to another MealMate feature
  is not performed automatically when the favorite control is activated.

## Out of scope

- Authentication and user accounts.
- Synchronization of favorites between devices or users.
- Backend APIs and database storage.
- Real-time updates.
- Sharing favorite recipes.
- Multiple named collections of favorites.
- Creating, editing or deleting recipes.
- Rating or reviewing recipes.
- Recipe recommendation or personalization algorithms.
- Calendar scheduling or shopping-list generation from favorite recipes.
- Exporting or printing the favorite recipe list.
- Downloading or using favorites as offline application data.
- Importing or merging favorites from external sources.

## Open questions

None. The feature uses the existing demo-recipe collection, dedicated
Favorite Recipes page shown in the mockups, browser-local persistence and
restorable demo data, consistent with the project's Status 1 scope.
