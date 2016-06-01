## Vytvoření widgetu:
Widget je v základu třída (_dědící z `AbstractWidget`_), která je zadefinována v konfiguraci. 

    // LastProducts.php
    class LastProducts extends TableWidget{
       
        // Každý widget musí mít definován název !!!
        protected $name = "last_added_products"; 

        // pokud použijeme vlastní šablonu, tak daná šablona musí dědit minimálně z: "TrinityWidgetsBundle::widget_table_layout.html.twig"
        protected $template = "@NecktieAdmin/Widgets/lastAddedProducts.html.twig"; 
 
         public function __construct( EntityManager $em )
         {
           $this->em = $em;
         }
         
         //Nakonec je potřeba nastavit obsah:
         public function buildTable( array $attributes = [ ] ){
            //Obsah Widgetu
         }
    }

## Zaregistrování: 

    // widgets.yml
    necktie.last_added_products:
       class: Necktie\AdminBundle\Widgets\DashboardWidgets\LastProducts
       arguments: [@doctrine.orm.entity_manager]
       tags:
           - { name:trinity.widget, alias: last_added_products }

##Nastavení:

####Titulek widgetu: 
Titulek widgetu se zobrazí v záhlaví widgetu (viz layout widgetu)

    protected $title = "Last added products";


####Template:
Custom šablona pro widget, která by měla dědit z widget layoutu. 

     protected $template = "path/file.html.twig"

####Widget layout:

* `widget_layout.html.twig ` - obecní šablona
* `widget_table_layout.html.twig` - šablona pro tabulky
* `widget_chart_layout.html.twig` - šablona pro grafy

###Rozšíření Widgetů:

####Widget Table (TableWidget):
Speciální widget pro vykreslování tabulkových widgetů.
   
    $this->addColum("column", "column_name", "width");
    $this->setData(array);

    public function buildTable( array $attributes = [ ] )
    {
        $this->addColumn('id', '#', "10%"); 
        $this->addColumn('name', 'Name');
        $this->addColumn('createdAt', 'Created at');

        $users = $this->em->getRepository('NecktieAppBundle:Product')->findLast( 5 );
        $this->setData($users);
    }

**Vykreslování**

Extend šablony: `{% extends "TrinityWidgetsBundle::widget_table_layout.html.twig" %}`

Definice sloupce: `{% block widget_table_cell_COLUMN %} {{ value }}  {% endBlock %}`

Dostupné proměnné: `value`, `row` (entita)

**Příklad vytvoření odkazu:**

    {% block widget_table_cell_COLUMN %} 

        <a href="{{ row.link}}"> {{ value }} </a>
    
    {% endBlock %}


####Graf Table (ChartWidget):
Speciální widget pro grafy. [Google charts](https://developers.google.com/chart/). 
    
    chartType - definice typu grafu z google charts.


    public function buildChart( array $attributes = [ ] )
    {
        $context = $attributes;

        $users   = $this->em->getRepository('NecktieAppBundle:User');
        $expired = count($users->findBy(['expired' => true]));
        $active  = count($users->findBy(['expired' => false]));
        $banned  = count($users->findBy(['enabled' => false]));

        $context['data'] = [ // data pro graf
            ['Users', 'Status'],
            ['Active',  $active ],
            ['Expired', $expired],
            ['Banned',  $banned]
        ];

        $context['options'] = [  // nastavení grafu
            'title'  => 'Chart of active, expired and banned users',
            'width'  => 465,
            'height' => 345,
            'legend' => [ "position" =>'bottom']
        ];

        return $context;
    }

**Vykreslení**

`WidgetScript` je blok s javascriptem. Pokud budete chtít použít jiný graf, konfiguraci či cokoliv jiného, zde máte tu možnost. 

    {% block widgetScript %}
        <script>
            google.load("visualization", "1.1", {packages: ["corechart"]});
            google.setOnLoadCallback(drawChart);

            function drawChart() {

                var data = google.visualization.arrayToDataTable(
                        {{ data|json_encode|raw }}
                );

                var chart = new google.visualization.{{ chartType }}(document.getElementById('{{ widget.name }}'));
                chart.draw(data, {{ options|json_encode|raw }});
            }
        </script>
    {% endblock %}   
 


####Widget Small (SmallWidget):
Speciální neodstranitelný a neřesunutelný widget.
   
    public function buildSmall( array $attributes = [ ] )
    {
        $context = $attributes;

        $allUsers=$this->em->getRepository('NecktieAppBundle:User')->count();
        $thisMonthUsers=0;

        foreach($this->em->getRepository('NecktieAppBundle:User')->lastLogin() as $lastLogin)
        {
            if($lastLogin['lastLogin'])
                if( $lastLogin['lastLogin']->format('m')===date('m'))
                    $thisMonthUsers++;
        }
        $context['titleCounter']=$thisMonthUsers;
        $context['percent']=(($thisMonthUsers/$allUsers)*100);
        $context['color'] = "#00bcd4";
        $context['icon'] = "trinity trinity-money";
        return $context;
    }

**Vykreslování**

Extend šablony: `{% extends "TrinityWidgetsBundle::widget_small_layout.html.twig" %}`

Povinné proměnné: `titleCounter`, `icon`, 'color', 'percent'

