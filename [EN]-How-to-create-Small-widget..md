#Small widget:
  For adding small widget need only two things:
  1. Php file in Necktie\AdminBundle\Widgets\SmallWidgets\

        `<?php`
        `namespace Necktie\AdminBundle\Widgets\SmallWidgets;` 
        `use Trinity\Bundle\WidgetsBundle\Widget\AbstractSmallWidget;`
        `/**`
        `* Class Orders`
        `* @package Necktie\AdminBundle\Widgets\SmallWidgets`
        `*/`
        `class WidgetName extends AbstractSmallWidget`
        `{`
    
            `/** @var string  */`
            `protected $name = 'widget_name';`
    
           `/** @var  Foo */`
           `protected $foo;`
    
           `/** @var string */`
           `protected $title = 'Short description';`
    
    
           `/**`
            `* WidgetName constructor.`
            `*`
            `* @param Foo $foo`
            `*/`
           `public function __construct(Foo $foo)`
           `{`
               `$this->foo = $foo;`
           `}`
    
    
           `/**`
            `* @param array $attributes`
            `*`
            `* @return mixed`
            `* @throws \Doctrine\ORM\NonUniqueResultException`
            `* @throws \Doctrine\ORM\NoResultException`
            `*/`
           `public function buildSmall(array $attributes = [ ])`
           `{`
               `$context = $attributes;`
    
               `$dataAsPercent = $this->foo->bar('foobar');`
       
               `// That big number on left top corner`
               `$context['titleCounter']=$receivedWithoutRefunds;`
               `$context['percent']=$dataAsPercent;`
               `$context['color'] = '#FFFFFF'; // some color`
               `$context['icon'] = 'trinity trinity-icon'; // some icon (trinity or bowtie)`
               `return $context;`
           `}`
          `}`
     
  2. Add widget to widgets.yaml  
          `necktie.widget_name:`
              `class: Necktie\AdminBundle\Widgets\SmallWidgets\WidgetName`
              `arguments: ["@foo"]`
              `tags:`
                  `- { name: trinity.widget, alias: widget_name }`
