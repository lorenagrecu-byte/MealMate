# Shopping List Organization

## Purpose

Allow a MealMate user to organize a shopping list by creating and
editing items, assigning a quantity and unit, grouping items by
category, marking purchases as bought and removing items. The feature
supports the current Status 1 front-end stage with demo data and
browser-local persistence.

The user is a person planning grocery purchases. The interface text
is in English and follows the project's dark green, sage green,
light green, cream and white visual style.

## Behavior

- When the user opens the Shopping List page, the application shows
  the existing demo items grouped under category headings.
- Items not assigned to a category are shown in an "Other" category.
- The application may show an empty state when no shopping items exist.
  The empty state contains an action that opens the add-item form.
- The user can add an item by entering a name, quantity, unit and
  category. The item name is required.
- When the user submits a valid add-item form, the item appears in the
  selected category and the form closes.
- When the user submits an add-item form with a missing item name, the
  application keeps the form open and displays a clear validation
  message.
- The category field offers the demo categories available in the
  application and an "Other" option. The unit field offers suitable
  demo units, such as piece, kg and l.
- The user can edit an existing item's name, quantity, unit and
  category. The quantity must be a number greater than zero.
- When an edit is valid, the item is updated and is moved to the
  selected category if the category changed.
- When an edit is invalid, the application keeps the edit form open
  and shows a validation message near the invalid field.
- The user can mark an item as bought by activating its bought
  checkbox or control.
- When an item is marked as bought, it remains in the same category
  and is shown as completed, for example with a struck-through name.
- The user can mark a bought item again to return it to the not-bought
  state. The completed styling is removed.
- The user can delete an item from its item controls.
- When deletion is confirmed, the item disappears from the shopping
  list. When deletion is cancelled, the item remains visible.
- Category headings and items remain visually readable on desktop and
  mobile screen sizes.
- The shopping list is saved in browser localStorage after add, edit,
  delete and bought-state changes.
- After a page refresh, the application restores the shopping list
  from browser localStorage.
- Invalid or unavailable localStorage data does not prevent the page
  from loading. The application uses the demo items as a fallback.
- The application provides a visible way to restore demo data. Restoring
  demo data replaces the current locally stored shopping list with the
  original demo items.

## Out of scope

- Authentication and user accounts.
- Synchronization between devices or users.
- Backend APIs and database storage.
- Real-time updates.
- Sharing a shopping list with another user.
- Integration with the meal calendar or recipes.
- Recipe-based generation of shopping-list items.
- Budget, price or cost calculation.
- Store navigation, aisle optimization or store-specific locations.
- Barcode scanning.
- Inventory or pantry management.
- Multiple named shopping lists.
- Creating, renaming or deleting category definitions.
- Drag-and-drop manual ordering.
- Alphabetical sorting controls.
- Export, print or offline application support.

## Open questions

None. The unresolved organization, actions, persistence and quantity
requirements have been resolved for this specification.
