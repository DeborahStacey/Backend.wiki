When it comes to adding a new endpoint from scratch there are several things that need to be done. This will attempt to give you a good idea of what those things are.

When getting started with the creation of a new endpoint you will always need to have a provider that will give access to it. What is meant by this is you need to create a link of which a user will be able to hit and this is done by creating a new provider. Below is a basic setup of a template provider.


    <?php
    namespace WellCat\Providers;

    use Silex\Application;
    use Silex\ControllerCollection;
    use Silex\ControllerProviderInterface;
    use Silex\ServiceProviderInterface;
    use WellCat\Controller\<Name>Controller;
    use WellCat\JsonResponse;

    class <Name>ControllerProvider implements ControllerProviderInterface, ServiceProviderInterface
    {

        /**
         * Registers
         */
        public function register(Application $app)
        {
            $app['api.<controllerShortName>'] = $app->share(function () use ($app) {
                return new <Name>Controller($app);
            });
        }

        public function boot(Application $app)
        {

        }

        /**
         * Returns routes to connect to the given application.
         *
         * @param Application $app An Application instance
         *
         * @return ControllerCollection A ControllerCollection instance
         */
        public function connect(Application $app)
        {
            $controllers = $app['controllers_factory'];

            $controllers
                ->get('/<endpoint>', 'api.<controllerShortName>:<FunctionToCall>')
            ;

            return $controllers;
        }
    }


With the above code there are a few things noted in "<>". Inside of them are descriptions as to what goes there. Also where it says '->get' this is the type of request being made the other options are as follows:

    ->post
    ->put
    ->delete

There is also a `->before` method that will be run prior to running the actual request. If you want to have a before in a endpoint action it would be setup like so:

    $controllers
        ->get('/<endpoint>', 'api.<controllerShortName>:<functionToCall>')
        ->before(<someVariableFunctionCall>)
    ;

Once you have a Provider setup you will have also defined a controller that it will be need to linked to where the functions can be found. This is called a controller below is a template controller file below that can be used.

    <?php
    namespace WellCat\Controllers;

    use PDO;
    use Silex\Application;
    use Symfony\Component\HttpFoundation\Request;
    use WellCat\JsonResponse;

    class <NameController>
    {
        protected $app;

        public function __construct(Application $app)
        {
            $this->app = $app;
        }

        public function <FunctionName>()
        {
            //perform some sort of action here...

            //return some sort of JsonResponse If you want to know more review the JsonResponse Wiki
            return new JsonResponse();
        }
    }


Similar to before the "<>" have to be replaced with the named indicators. But it is important to note that for all the files it is very important to have the names of each of them the same as the name inside of the files. E.g., If you name the controller "UserController" you must name the file "UserController.php". You can review the Providers and Controllers folder to see the current naming convention.

Lastly to finish up creating a new endpoint you need to inform the application that it exist therefore you need to modify the "api.php" file found in the root directory. You will need to add the following code below before `$app->run()` and replace the "<>" with the corresponding information needed. Also you will need to add in another line just below the vendor autoload it should be in the following format:

`use WellCat\Providers\<Name>ControllerProvider;`.


    $<name>ConProv = new <Name>ControllerProvider();
    $app->register($<name>ConProv);
    $app->mount('/<preLinkIfWanted>', $<name>ConProv);
