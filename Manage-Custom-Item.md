This page will explain how to manage (create, delete and get) items from ItemCreator.

First, get back to the ICAPI (check [Introduction](https://github.com/SkyCraft78/ItemCreator/wiki/Introduction)), we'll define it as `api` here and on every other page related to the Developer API.

## Getting Items

Once you got the IC API, you can simply use the following method for retrieving and generating a created CustomItem:

```java
@Nullable CustomItem item = api.getItemFromId("item_id");
```

The item can be null if an item with that id doesn't exist.

## Creating an item

You can also create a blank Custom Item using the same method as above, providing the `force` parameter. It will indicate either or not force the creation of the item if it doesn't exist:

```java
@Nullable CustomItem item = api.getItemFromId("item_id", true);
// The same as : (Available since 2.2.0)
@Nullable CustomItem item = api.createItem("item_id");
```

> Note: If an item already exists with the provided id, it will return this item instead of throwing an exception. You can use `api.exists("item_id")` to check whether the item exists to not.