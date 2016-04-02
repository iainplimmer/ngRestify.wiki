<html>
    <head>
        <title>ngRestify Test Application!</title>
        <script src='https://ajax.googleapis.com/ajax/libs/angularjs/1.5.0/angular.min.js'></script>
        <script src="https://rawgit.com/iainplimmer/ngRestify/master/ngRestify.js"></script>
        <script>
            angular.module('ngTestRestify',['ngRestify'])
            .config(function (RestifyApiUrlProvider) {
                RestifyApiUrlProvider.SetApiUrl('https://api.github.com/');
            })
            .controller('TestController', function cont (Restify) {
                var vm = this;
                Restify.Get('users/iainplimmer/repos').then(function success (response){
                    vm.repositories = response;
                });
            });         
        </script>
    </head>
    <body ng-app="ngTestRestify" ng-controller="TestController as ctrl">
        <div ng-repeat="item in ctrl.repositories" ng-bind="item.url"></div>
    </body>
</html>