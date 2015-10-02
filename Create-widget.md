## Vytvoření widgetu:
Widget je v základu třída (_dědící z AbstractWidgetu_), která je zadefinována v konfiguraci. 

    // LastProducts.php
    class LastProducts extends TableWidget{
        protected $name = "last_added_products"; // Každý widget musí mít definován název !!!

        protected $template = "@NecktieAdmin/Widgets/lastAddedProducts.html.twig"; // pokud použijeme vlastní šablonu, tak daná šablona musí dědit minimálně z: "TrinityWidgetsBundle::widget_table_layout.html.twig"
 
         public function buildWidget( array $attributes = [ ] ){
           // konfigurace widgetu - čary mary tu.
         }
    }

## Zaregistrování: 

    // services.yml
    necktie.last_added_products:
       class: Necktie\AdminBundle\Widgets\DashboardWidgets\LastProducts
       arguments: [@doctrine.orm.entity_manager]
       tags:
           - { name:trinity.widget }

    // vypsaní widgetu v twigu.
    {{ renderWidget('widget_name') }}
    

##Nastavení:

###Titulek widgetu: 
Titulek widgetu se zobrazí v záhlaví widgetu (viz layout widgetu)

    protected $title = "Last added products";

###Typ widgetu:
Typ widgetu definuje, kde se zobrazí.

    protected $type = "dashboard";

###Template:
Custom šablona pro widget, která by měla dědit z widget layoutu. 

     protected $template = "path/file.html.twig"

###Widget layout:

* widget_layout.html.twig
* widget_table_layout.html.twig
* widget_chart_layout.html.twig