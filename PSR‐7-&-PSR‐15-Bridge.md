## Intent
Pipeline intents on assisting you with PSR-15 implementation of Request Hander and Middleware as a [Queue based Request Handler](https://www.php-fig.org/psr/psr-15/meta/#queue-based-request-handler). The approach is expected to work on the following scenario:
- The Request Handler's implementing concrete class have a `Handler::add($middleware)` method (or similar method name) to collect middlewares and stack it.
- Inside `Handler::handle()` method, the Pipeline Bridge is used to transform the stacked middlewares into pipes.
- The Pipeline API can then be initialized. Keep in mind to pass the _**`$request`**_ to pipeline's `Pipeline::use()` method. The subject to send to pipeline will obviously be an initial response instance.
- When client invokes the handle method, middlewares added using `Handler::add($middleware)` method will process in order (_First Come First Process basis_) they were stacked/queued.
- Handler can directly return the response back to client or capture the response for further manipulation.

## How to implement?

### Main Request Handler
The `TheWebSolver\Codegarage\Lib\PipelineBridge` seamlessly handles middlewares coming to the Request Handler, piping through the pipeline and getting the response back.

In `MainHandler.php` file:

```php
class MainHandler implements RequestHandlerInterface {
	/**
	 * Middlewares converted to pipeline handlers using pipeline bridge.
	 *
	 * @var array<\TheWebSolver\Codegarage\Lib\PipeInterface>
	 */
	private array $middlewares;

	/**
	 * Fallback can be anything. Possible actions are:
	 * - A lambda function added to the current route.
	 * - A controller method converted to first-class callable. Eg: `$controller->show(...)`.
	 * 
	 * @param Closure(ServerRequestInterface $request, ResponseInterface $response): ResponseInterface $fallback
	 */
	public function __construct(private readonly Closure $fallback) {}

	public function add(string|Closure|MiddlewareInterface $middleware): void {
		$this->middlewares[] = PipelineBridge::middlewareToPipe($middleware);
	}

	public function handle(ServerRequestInterface $request): ResponseInterface {
		$response = (new Pipeline())
			->use($request)
			->send(subject: new Response())
			->through(pipes: $this->middlewares)
			->sealWith( fallback: static fn(Throwable $e): ResponseInterface => (new NotFoundResponse()))
			->thenReturn();

		return $response instanceof NotFoundResponse ? $response : ($this->fallback)($request, $response);
	}
}
```

### Application Bootstrap

```php
// Fallback Action that accepts pipeline response as second argument. This implementation
// is just a demonstration and you may bootstrap it in your application-specific way.
$fallback = static fn(
	ServerRequestInterface $request,
	ResponseInterface $response
): ResponseInterface => $response->withStatus(code: 200);

// The main handler that uses Pipeline Bridge to handle stacked middlewares.
$handler = new MainHandler($fallback);

// Add middlewares as required by your application. Can accept either a Middleware instance.
$handler->add(new AuthMiddleware());
// Or a middleware classname.
$handler->add(RouteMiddleware::class);
// Or a Closure that have same signature to be compatible with "MiddlewareInterface::process()" method.
$handler->add(
	static fn(ServerRequestInterface $request, RequestHandlerInterface $handler): ResponseInterface
		=> $handler->handle($request)
);

// Get the final response.
$response = $handler->handle(ServerRequestFactory::fromGlobals());
```