Here's the simplest usage of the API to make a GET request, just include the script, make a reference to the module and off you go. No mess, one function call, then resolve the promise how YOU want to.

    <html>
    <head>
        <title>ngRestify Test Application!</title>
        <script src='https://ajax.googleapis.com/ajax/libs/angularjs/1.5.0/angular.min.js'></script>
        <script src="https://rawgit.com/iainplimmer/ngRestify/master/ngRestify.js"></script>
        <script>
            angular.module('ngTestRestify',['ngRestify'])
            .controller('TestController', function cont (Restify) {
                var vm = this;
                Restify.Get('https://api.github.com/users/iainplimmer/repos')
                .then(function success (response){
                    vm.repositories = response;
                });
            });         
        </script>
    </head>
    <body ng-app="ngTestRestify" ng-controller="TestController as ctrl">
        <div ng-repeat="item in ctrl.repositories" ng-bind="item.url"></div>
    </body>
</html>