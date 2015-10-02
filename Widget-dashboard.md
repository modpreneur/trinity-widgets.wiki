##Widget dashboard:
Dashboard je soupis uživatelských widgetů, které si může uživatel nastavit podle svých představ. 

![Dashboard](https://github.com/modpreneur/trinity-widgets/blob/dev/dashboard.png)

Pokud chceme registrovat widget pro dashboard, tak nastavíme typ widgetu jako "dashboard". Takto registrované widgety se pak zobrazí v nabídce na hlavní stránce, kde si je uživatel může zakliknout a zobrazit. 

    // Custom_Widget.php
    protected $type = "dashboard"; 

###Dashboard layout:

* dashboard.html.twig

###Mazatelné widgety:
Třída s widgetem musí registrovat interface IRemovable. 