#Dashboard Widgets
   For creating dashboardWidget are needed 2 or 3 things:
      1. Create Php file in Necktie\AdminBundle\Widgets\DashboardWidgets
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
This part is optional and it depends if you are satisfied with basic template, if you skip this line, you dont need to follow step 3
            protected $template = '@NecktieAdmin/Widgets/lastInvoicesWidget.html.twig';

            /** @var string */
            protected $name = 'widhet_name';

            /** @var  EntityManager */
            protected $em;

            /** @var string */
            protected $title = 'Last invoices';

            /** @var string */
            protected $type = 'dashboard';
            
            /** @var string  */
            protected $routeName = 'logger';

            /** @var string  */
            protected $gridParameters = '#tab7';  //can be also used for redirect to ID (#tab2 atc.)

            /**
             * ProjectsListWidget constructor.
             *
             * @param EntityManager $em
             */
            public function __construct(EntityManager $em)
            {
                $this->em = $em;
            }


            /**
             * @param array $attributes
             *
             * @return mixed
             */
            public function buildTable(array $attributes = [])
            {
                $this->addColumn('id', '#', '13%');
                $this->addColumn('createdAt', 'Created');
                $this->addColumn('user', 'User');
                $this->addColumn('client', 'Project');
                $this->addColumn('totalProfit', 'Profit');

                $invoices = $this->em->getRepository('NecktieAppBundle:Invoice')->findLast(7);
                $this->setData($invoices);
            }
        }
      2.
      3.