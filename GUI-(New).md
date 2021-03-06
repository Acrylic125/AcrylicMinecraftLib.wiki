W.I.P

```java
  MiddleGUIComponent middleGUIComponent = MiddleGUIComponent.builder()
                .offsetRight(1)
                .initialRow(2).totalItemsInMenu(30).build();
        for (int i = 0; i < 1000; i++) {
            middleGUIComponent.addGUIItem(new BasicGUIItem(ItemBuilder.of(Material.IRON_SWORD).build()));
        }
        PaginatedComponent paginatedComponent = PaginatedComponent.builder(middleGUIComponent)
                .addPageButton(0, new IncrementPageButton(ItemBuilder.of(Material.REDSTONE_BLOCK).build(), -1))
                .addPageButton(8, new IncrementPageButton(ItemBuilder.of(Material.EMERALD_BLOCK).build()))
                .build();
        InventoryUIBuilder inventoryUIBuilder = new InventoryUIBuilder();
        inventoryUIBuilder
                .rows(6)
                .addItem(0, ItemBuilder.of(Material.DIAMOND_SWORD))
                .addItem(1, ItemBuilder.of(Material.EMERALD_BLOCK))
                .removeItem(0);
        GUIItem guiItem = new CustomClickableItem(ItemBuilder.of(Material.IRON_SWORD).shiny(true).build(),
                (event, button) -> Bukkit.broadcastMessage("Clicked something!")
        );
        privateGUI = PrivateGUI.builder()
                .inventory(inventoryUIBuilder)
                .cancelInventoryClick(true)
                .clickListener(clickEvent -> {
                    Bukkit.broadcastMessage("CLICKED!");
                })
                .closeListener(closeEvent -> {
                    Bukkit.broadcastMessage("Closed!");
                })
                .addComponent(paginatedComponent)
                .staticComponent(GUIStaticComponent.builder()
                        .addComponent(3, guiItem)
                        .build())
                .build();
```