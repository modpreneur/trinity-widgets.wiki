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

      2.
      3.