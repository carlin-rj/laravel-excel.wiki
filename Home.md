[Laravel-excel 一款基于xlswriter的laravel扩展包](https://github.com/carlin-rj/laravel-excel#laravel-excel-%E4%B8%80%E6%AC%BE%E5%9F%BA%E4%BA%8Exlswriter%E7%9A%84laravel%E6%89%A9%E5%B1%95%E5%8C%85)
Latest Stable Version Total Downloads Latest Stable Version PHP Version Require License

xlswriter是一款高性能的php excel读写扩展，Laravel-excel基于[SpartnerNL/Laravel-Excel](https://github.com/SpartnerNL/Laravel-Excel)代码上，切换成xlswriter扩展。 如果您的项目使用的是[SpartnerNL/Laravel-Excel](https://github.com/SpartnerNL/Laravel-Excel)并且出现大数据导出性能问题，你不想修改大量的代码，那么当前的包可能会很适合你。 当然目前的包不可能百分之百兼容所有功能，目前只实现了部分基础的功能。

[Xlswriter文档](https://xlswriter-docs.viest.me/zh-cn)

[如果本扩展帮助到了你 欢迎star。](https://github.com/carlin-rj/laravel-excel#%E5%A6%82%E6%9E%9C%E6%9C%AC%E6%89%A9%E5%B1%95%E5%B8%AE%E5%8A%A9%E5%88%B0%E4%BA%86%E4%BD%A0-%E6%AC%A2%E8%BF%8Estar)
[如果本扩展有任何问题或有其他想法 欢迎提 issue与pull request。](https://github.com/carlin-rj/laravel-excel#%E5%A6%82%E6%9E%9C%E6%9C%AC%E6%89%A9%E5%B1%95%E6%9C%89%E4%BB%BB%E4%BD%95%E9%97%AE%E9%A2%98%E6%88%96%E6%9C%89%E5%85%B6%E4%BB%96%E6%83%B3%E6%B3%95-%E6%AC%A2%E8%BF%8E%E6%8F%90-issue%E4%B8%8Epull-request)
[Laravel-excel使用教程](https://github.com/carlin-rj/laravel-excel#laravel-excel%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B)
[环境要求](https://github.com/carlin-rj/laravel-excel#%E7%8E%AF%E5%A2%83%E8%A6%81%E6%B1%82)
xlswriter >= 1.3.7
PHP >= 8.0 安装请按照XlsWriter的官方文档:[安装教程](https://xlswriter-docs.viest.me/zh-cn/an-zhuang)
[安装](https://github.com/carlin-rj/laravel-excel#%E5%AE%89%E8%A3%85)
composer require mckue/laravel-excel
发布mckue-excel.php配置文件:

php artisan vendor:publish --provider="Mckue\Excel\ExcelServiceProvider" --tag=config
[1.命令](https://github.com/carlin-rj/laravel-excel#1%E5%91%BD%E4%BB%A4)
[1.1 查看xlswriter扩展是否正常安装](https://github.com/carlin-rj/laravel-excel#11-%E6%9F%A5%E7%9C%8Bxlswriter%E6%89%A9%E5%B1%95%E6%98%AF%E5%90%A6%E6%AD%A3%E5%B8%B8%E5%AE%89%E8%A3%85)
 php artisan php-ext-xlswriter:status