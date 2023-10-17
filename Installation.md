# Installation
```shell
composer require thanhvo-cse/magento2-filterslider
```

# Usage
## Product attribute
This slider filter is supported for 2 input types
* price
* number

![Screenshot 2023-10-17 at 06 02 02](https://github.com/thanhvo-cse/magento2-filterslider/assets/28495119/76022c7c-e047-4f00-bcf6-8e94418c2b42)
## Turn it on/off
* Set "Filter as slider" as "Yes" to transform the layered navigation to slider.
+ Filter slider "from" / "to" pattern: Format of the number, can concatenate text and insert html tags as well.
> _Example_
> ```html
> <span>Below</span><span>%s|2</span>
> ```
> %s: number<br>
> 2: precision

![Screenshot 2023-10-18 at 06 36 19](https://github.com/thanhvo-cse/magento2-filterslider/assets/28495119/2f93a9eb-a69e-4932-b7fb-4e9a62ab20dd)

