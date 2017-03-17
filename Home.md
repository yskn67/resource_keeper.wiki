Welcome to the resource_keeper wiki!

## 説明

resource_keeperはslackのchannelごとにresource_typeとresourceを管理することができる。  
resource_typeはchannelごとに複数登録でき、resourceはresource_typeごとに複数登録できる。  
コマンドはresource_keeperとして登録したbotに対してのメンションで実行できる。  
例) @rkeeper list  

## コマンド(resource_type向け)

### list

そのchannelに登録されているresource_typeが表示される。

### add [resource_type]

そのchannelに指定したresource_typeが追加される。

### remove [resource_type]

そのchannelから指定したresource_typeとそのresource_typeに属するresourceが削除される。

## コマンド(resource向け)

### list [resource_type]

そのchannel内で指定したresource_typeに紐ずくresourceが表示される。  
resourceのlock状況も表示される。  
FIXME: lockしたユーザがいるとメンションが飛ぶ  

### add [resource_type] [resource]

そのchannel内で指定したresource_typeに紐ずくresourceが追加される。

### remove [resource_type] [resource]

そのchannel内で指定したresource_typeに紐ずくresourceが削除される。

### lock [resource_type] [resource]

そのchannel内で指定したresource_typeに紐ずくresourceをlockする。  
すでにlockしているユーザが存在する場合lockはできない。  

### unlock [resource_type] [resource]

そのchannel内で指定したresource_typeに紐ずくresourceをunlockする。  
unlockはそのresourceをlockしたユーザしかできない。  

### force_unlock [resource_type] [resource]

そのchannel内で指定したresource_typeに紐ずくresourceをunlockする。  
全てのユーザがunlockできる。  