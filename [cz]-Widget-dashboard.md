##Widget dashboard:
Dashboard je místem, který si uživatel nastavuje podle svých představ a jeho základním kamenem jsou widgety. Tyto widgety si nesou určitou velikost a pořadí, které definuje uživatel. 

![Dashboard](https://github.com/modpreneur/trinity-widgets/blob/dev/dashboard.png)

####Jak to funguje:
Pokud chceme, aby každý uživatel měl možnost vlastní nástěnky, musíme od uživatele zjistit jaké widgety na své nástěnce má. Od toho je `IUserDashboard` interface, který definuje, že uživatel musí mít metody `getWidgetsDashboard` a `setWidgetsDashboard`, které se postarají o nastavení či vrácení instance `WidgetsDashboard`, která je nositelem všech uživatelských widgetů. 


##Widgety na nástěnce
Pokud chceme registrovat widget pro dashboard, tak nastavíme **typ** widgetu jako `dashboard`. Takto registrované widgety se pak zobrazí v nabídce na hlavní stránce, kde si je uživatel může zakliknout a zobrazit. 

    // Custom_Widget.php
    protected $type = "dashboard"; 

###Dashboard layout:

* dashboard.html.twig

###Mazatelné widgety:
Třída s widgetem musí registrovat interface IRemovable. 

###Widgety s možnou změnou velikosti
Třída s widgetem musí obsahovat interface Resizable.

