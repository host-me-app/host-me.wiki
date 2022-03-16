# Resume
One of the main structure feature is the bottom bar menu, to access easily to all the pages of the hostme app
## How it is organized
The menu page is organised like this: 
- in the **res/menu** folder, there is a `bottom_nav_menu.xml` file that create the bottom navigation bar with the different icons.
- in the **res/navigation** folder, the `mobile_navigation.xml` file is used to keep track of all the fragments used in the app
- in the **res/menu** folder, there is a `bottom_nav_menu.xml` file that create the bottom navigation bar with the different icons.

- in the java folder, all fragments are stored in a personalised ui folder, for exemple `ui/account/AccountFragment` and `ui/account/AccountViewModel`

-> all of this is then used by the `MenuActivity`,that linked all of the fragments togethers via the navigation file and bind it with the bottom bar menu `nav_view`

# Fragments

## Search Fragment

## Add Fragment

## Favorites Fragment

## Chat Fragment

## Account Fragment