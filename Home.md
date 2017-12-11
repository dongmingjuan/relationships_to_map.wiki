Welcome to the relationships_to_map wiki!
### demo1
1. 
```
  <%= f.association :url_addresses, label_method: :site_url, value_method: :id %>
```
2.
```
def user_params
     params.require(:user).permit(:user_name, :site_url, :email, :password, :password_confirmation, :role, url_address_ids: [])
end
```
3.
```
  has_many :url_addresses
```
4.
```
  belongs_to :user
```
备注：
![](https://ws4.sinaimg.cn/large/006tKfTcgy1fmd2b6bxs2j30ri0kb0wk.jpg)