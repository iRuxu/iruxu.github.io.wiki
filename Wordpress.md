#### 主题小工具
1.在主题functions.php中注册
```php
register_sidebar(
    array(
        'name'          => __( 'User Panel', 'twentysixteen' ),
        'id'            => 'sidebar-4',
        'description'   => __( 'User login and profile,etc.', 'twentysixteen' ),
        'before_widget' => '<section id="%1$s">',
        'after_widget'  => '</section>',
        'before_title'  => '<h2 class="widget-title">',
        'after_title'   => '</h2>',
    )
);
```

2.调用小工具
```php
<?php dynamic_sidebar( 'sidebar-4' ); ?>
```

#### 自定义组件
1.创建一个文件存储widget继承类
[Create Class](https://codex.wordpress.org/Widgets_API)
https://www.wpdaxue.com/integrating-in-wordpress.html
```php
class WP_Widget_UserPanel extends WP_Widget {
    public function __construct() {
        $widget_ops = array(
            'classname'                   => 'widget_panel',
            'description'                 => __( 'Post all kinds of articles.' ),
            'customize_selective_refresh' => true,
        );
        parent::__construct( 'userpanel', __( '✿ 写作台' ), $widget_ops );
    }
}

add_action( 'widgets_init', function (){
    register_widget('WP_Widget_UserPanel');
});
```

#### 自定义菜单
1.主题functions.php注册菜单
```php
register_nav_menus(
    array(
        'primary' => __( 'Primary Menu', 'twentysixteen' ),
        'social'  => __( 'Social Links Menu', 'twentysixteen' ),
        'panel'  => __( 'User Panel', 'twentysixteen' ),
    )
);
```

2.主题中调用
```php
<?php wp_nav_menu( array( 'theme_location' => 'links' )); ?>
```

更多参数
```php
<?php 
wp_nav_menu( array(
    'theme_location'  => '',//导航别名
    'menu'   => '', //期望显示的菜单
    'container'  => 'div',  //容器标签
    'container_class' => '',//ul父节点class值
    'container_id'  => '',  //ul父节点id值
    'menu_class'   => 'menu',   //ul节点class值
    'menu_id'   => '',  //ul节点id值
    'echo'  => true,//是否输出菜单，默认为真
    'fallback_cb' => 'wp_page_menu',  //菜单不存在时，返回默认菜单，设为false则不返回
    'before' => '', //链接前文本
    'after'  => '', //链接后文本
    'link_before'  => '',   //链接文本前
    'link_after'  => '',//链接文本后
    'items_wrap'  => '<ul id="%1$s" class="%2$s">%3$s</ul>',   //如何包装列表
    'depth' => 0,   //菜单深度，默认0
    'walker' => ''  //自定义walker
  ) );
?>
```

#### 调用默认媒体上传
1.加载媒体初始化文件
```php
<?php wp_enqueue_media();?>
```

2.html部分（触发位置，自定义）
```html
<a id="x"></a>
```

3.脚本部分（返回的attachement，自定义插入iframe编辑器或input框）
可以实例化多个窗口          
```javascript
jQuery(function($){
    var upload_frame;   
    var value_id;   
    $('.m-post-attachment').on('click',function(event){   
        value_id =$( this ).attr('id');       
        event.preventDefault();   
        if( upload_frame ){   
            upload_frame.open();   
            return;   
        }   
        upload_frame = wp.media({   
            title: '上传',   
            button: {   
                text: '插入',   
            },   
            multiple: true   
        });
        upload_frame.on('select',function(){   
            attachment = upload_frame.state().get('selection').first().toJSON(); 
            //console.log(attachment) 
            var insert_html = ''
            if(attachment.type=='image'){
                insert_html = '<img class="u-attachment u-attachment-img" src="' + attachment.url + '" />';
            }else{
                insert_html = '<a class="u-attachment u-attachment-file" href="' + attachment.url + '">'+ attachment.filename +'</a>';
            }
            $('.wp-editor-wrap').find('iframe').contents().find('#tinymce').append(insert_html);
        });	   
        upload_frame.open();   
    })
})
```
https://codex.wordpress.org/Javascript_Reference/wp.media


#### 媒体库只显示当前用户的文件
```php
function my_upload_media( $wp_query_obj ) {
	global $current_user, $pagenow;
	if( !is_a( $current_user, 'WP_User') )
		return;
	if( 'admin-ajax.php' != $pagenow || $_REQUEST['action'] != 'query-attachments' )
		return;
	if( !current_user_can( 'manage_options' ) && !current_user_can('manage_media_library') )
		$wp_query_obj->set('author', $current_user->ID );
	return;
}
add_action('pre_get_posts','my_upload_media');
```

#### 解析shortcode
```
do_shortcode("[user_favorites]")
```