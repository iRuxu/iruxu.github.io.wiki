#### 修改主查询
```php
global $wp //当前
query_posts( $query ) 
wp_reset_query();
```

#### 创建查询
```php
global $wp_query //当前
$the_query = new WP_Query( $args );
wp_reset_postdata();
```

#### REST API
```php
wp_localize_script( 'wp-api', 'wpApiSettings', array(
    'root' => esc_url_raw( rest_url() ),
    'nonce' => wp_create_nonce( 'wp_rest' )
) );
<?php wp_enqueue_script( 'wp-api' ); ?>
```
```javascript
$.ajax( {
    url: request_url,
    method: 'POST',
    beforeSend: function ( xhr ) {
        xhr.setRequestHeader( 'X-WP-Nonce', wpApiSettings.nonce );
    },
    data:{
        'status' : action
    }
} ).done( function ( response ) {
    console.log( response );
} );
```

``` query
global $wp_query;
$wp 当前页面查询
```

#### 清除版本
```sql
DELETE FROM wp_posts WHERE post_type ='revision'
```