
``` PHP
<?php $pageComponent = pageLib::loadConf(dirname(__FILE__).'/uinavigation_cconfig.json'); ?>
```

``` PHP
<?php // gibt den Inhalt des getContent-Eingangs aus
    echo pageLib::getContent('getContent', $this->content, $pageComponent); ?>
```
    
``` JSON
"connector":[
    {
        "name": "getContent",
        "target": "UINavigation",
        "links": [
            {"path": "/view/button/help", "priority": "150"}
        ]
    }]
```

{
    "name": "getHelpButton",
    "outputType": "binary",
    "inputType": "",
    "method": "GET",
    "path": "/view/button/help"
}

``` PHP
public function getHelpButton( $callName, $input, $params = array() )
{
    $data = json_decode($input, true);
    $res = array('content'=>'');
    if (isset($data['cid'])){
        $URL = $data['externalURI']."/vendor/LGitLab/submit/course/".$data['cid'];
        $content = "<li><a href='{$URL}' class='plain image-button exercise-sheet-images' target='popup' onclick=\"window.open('{$URL}', 'popup', 'width=700,height=600,scrollbars=yes,location=no,directories=no,menubar=no,toolbar=no,status=no,resizable=yes')\" title='info' target='_blank'>GitLab-Hilfe</a></li>";
    
        $res = array('content'=>$content);
    }
    return Model::isOk(json_encode($res)); 
}
```