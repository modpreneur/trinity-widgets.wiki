# Trinity Widgets:

Tvorba widgetů pro Trinity Admin. 

[Vytvoření widgetů](Create-widget)

## Základní typy widgetů:
* AbstractWidget - Předek všech widgetů. 
* TableWidget - Widgety vypisující data v tabulce.
* ChartWidget - Widget zobrazující graf. 

## Vytvoření widgetu:
Widget je v základu třída, která je zadefinována v konfiguraci. 

    // LastProducts.php
    class LastProducts extends TableWidget{
        protected $name = "last_added_products"; // Každý widget musí mít definován název !!!

        protected $template = "@NecktieAdmin/Widgets/lastAddedProducts.html.twig"; // pokud použijeme vlastní šablonu, tak daná šablona musí dědit minimálně z: "TrinityWidgetsBundle::widget_table_layout.html.twig"
 
         public function buildWidget( array $attributes = [ ] ){
           // konfigurace widgetu - čary mary tu.
         }
    }
    
    // services.yml
    necktie.last_added_products:
       class: Necktie\AdminBundle\Widgets\DashboardWidgets\LastProducts
       arguments: [@doctrine.orm.entity_manager]
       tags:
           - { name:trinity.widget }

    // vypsaní widgetu v twigu.
    {{ renderWidget('widget_name') }}
    

###Titulek widgetu: 

    protected $title = "Last added products";

###Widget layout:

* widget_layout.html.twig
* widget_table_layout.html.twig
* widget_chart_layout.html.twig

##Widget dashboard:
Dashboard je soupis uživatelských widgetů, které si může uživatel nastavit podle svých představ. 
![Dashboard](https://github.com/modpreneur/trinity-widgets/blob/dev/dashboard.png)

Pokud chceme registrovat widget pro dashboard, tak nastavíme typ widgetu jako "dashboard". 

    // Custom_Widget.php
    protected $type = "dashboard"; 

###Dashboard layout:

* dashboard.html.twig




    