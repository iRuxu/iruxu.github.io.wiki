#### 修改主查询
```
global $wp //当前
query_posts( $query ) 
wp_reset_query();
```

#### 创建查询
```
global $wp_query //当前
$the_query = new WP_Query( $args );
wp_reset_postdata();
```

#### 清除版本
```sql
DELETE FROM wp_posts WHERE post_type ='revision'
```