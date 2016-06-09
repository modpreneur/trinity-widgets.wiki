#Dashboard Widgets
 For creating dashboardWidget are needed 2 or 3 things:

 1. Create Php file in Necktie\AdminBundle\Widgets\DashboardWidgets

  a) Table Widget 

        ` <?php`

         `namespace Necktie\AdminBundle\Widgets\DashboardWidgets;`

         `use ...

         `/**`
         `* Class WidhetName`
         `* @package Necktie\AdminBundle\Widgets\DashboardWidgets`
         `*/`
         `// That if is class removable and resizable depends on implements below`
         `class WidhetName extends TableWidget implements RemovableInterface, ResizableInterface`
         `{`

***

This part is optional and it depends if you are satisfied with basic template, if you skip this line, you dont need to follow step 3

            `protected $template = '@NecktieAdmin/Widgets/WidhetNameWidget.html.twig';`

***

            `/** @var string */`
            `protected $name = 'widhet_name';`

            `/** @var  EntityManager */`
            `protected $em;`

            `/** @var string */`
            `protected $title = 'Some Title';`

            `/** @var string */`
            `protected $type = 'dashboard';`
            
***

Folowing part is setting of href, adding this part you make your widget title work as link to $routename

      `      /** @var string  */`
            `protected $routeName = 'route'; // route can look like "product", "user" and so on`

            `/** @var string  */`
            `protected $gridParameters = '#tab1'; // this set the tab which will be shown and grid setting  `


***
Now we set displayed data


             `/**`
             `* ProjectsListWidget constructor.`
             `*`
             `* @param EntityManager $em`
             `*/`
            `public function __construct(EntityManager $em)`
            `{`
                `$this->em = $em;`
            `}`

            `/**`
             `* @param array $attributes`
             `*`
             `* @return mixed`
             `*/`
            `public function buildTable(array $attributes = [])`
            `{`
                `// sets which column will be displayed`
                `$this->addColumn('id', '#', '13%');`
                `$this->addColumn('createdAt', 'Created');`
               
                `// sets where are we take those columns`
                `$data = $this->em->getRepository('NecktieAppBundle:Entity')->MyFunction();`
                `$this->setData($data);`
            `}`
        `}`
   b) Chart Widget
Chart widget is allmost same as table widget except thre thing:

charts widget extends from  ChartWidget not TableWidget
chart widget have one more protected variable

    ` /** @var string */`
    `protected $chartType = 'SomeChartType'; // google visualisation type of chart`

chart widgets are build with buildChart instead of buildTable

    `/**`
      `* @param array $attributes`
      `*`
      `* @return mixed`
      `*/`
    `public function buildChart(array $attributes = [])`
    `{`
        `$context = $attributes;`

         // set which data to show and whot show when no data find.
        `if (...) {`
            `$context['data'] = [`
                `//this part depend``s on which widget have you chosed more on 'google visualization charts'`
            `];`
        `} else {`
            // show message
            `$context['empty'] = [`
                `'type' => 'message',`
                `'content' => 'No data',`
            `];`
            `//or own HTML:`
            `//$context['empty'] = [`
            `//'type'=>'HTML',`
            `//'content'=>'<foo></foo>',`
            `// ];`
        `}`
        // set chart option, more on 'google visualization charts'
        `$context['options'] = [`
            `'title' => 'Chart of active, expired and banned users',`
            `'width' => "100%",`
            `'height' => 345,`
            `'legend' => ["position" => 'bottom'],`
        `];`

        `return $context;`
    `}`

  2. Add widget to widgets.yaml  
          `necktie.widget_name:`

          `class: Necktie\AdminBundle\Widgets\DashboardWidgets\WidgetName`
          `arguments: ["@foo"]`
          `tags:`
            `- { name: trinity.widget, alias: widget_name }`
3. create template

template must extend from 

    `{% extends "WidgetsBundle::widget_table_layout.html.twig" %} `

or

    `{% extends "WidgetsBundle::widget_chart_layout.html.twig" %}`

if you want change some column in table widget use:

    `{% block widget_table_cell_cellKey %}`
        `{#content#}`
    `{% endblock %}`