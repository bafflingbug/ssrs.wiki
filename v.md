# tips字段说明
1. tips为数组字段，下称tips中的每一项为tip
2. 每个tip必须包含一个origin_port字段，此项对应为v2ray_config.json中的port
3. 每个tip可以包含[v2ray分享链接格式ver2](https://github.com/2dust/v2rayN/wiki/%E5%88%86%E4%BA%AB%E9%93%BE%E6%8E%A5%E6%A0%BC%E5%BC%8F%E8%AF%B4%E6%98%8E(ver-2))中声明的任意字段，如果v2ray_config.json中的port和tip中的origin_port相符合，会用tip中的配置来覆盖v2ray_config.json的配置
4. tip的本意是用来解决v2ray配合caddy或者nginx会导致v2ray_config.json中并不包含客户端所需的完整配置信息。如您不明白这些信息请不要随意添加tips
5. 不需要使用tips的时候，请直接省略这个字段（参加config.yaml中的第二个配置）