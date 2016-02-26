http://minineko.tistory.com/entry/PHP-%ED%99%95%EC%9E%A5%EC%9E%90-%EA%B5%AC%ED%95%98%EA%B8%B0-pathinfo

참조 : http://submit.tistory.com/5

$path_parts = pathinfo(`/www/htdocs/index.html`);

echo $path_parts[`dirname`]; // /www/htdocs
echo $path_parts[`basename`]; // index.html
echo $path_parts[`extension`]; // html
echo $path_parts[`filename`]; // since PHP 5.2.0 [index]