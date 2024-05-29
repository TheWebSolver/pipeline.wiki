## Intent
Pipeline intents on assisting you with PSR-15 implementation of Request Hander and Middleware as a [Queue based Request Handler](https://www.php-fig.org/psr/psr-15/meta/#queue-based-request-handler). The approach is expected to work on the following scenario:
- The Request Handler's implementing concrete class have a `Handler::add($middleware)` method (or similar method name) to collect middleware and stack it.
- Inside `Handler::handle()` method, the Pipeline Bridge is used to transform middlewares to pipes.
- The Pipeline API can then be initialized. Keep in mind to pass the _**`$request`**_ and current handler's instance _**`$this`**_ to pipeline's `Pipeline::use()` method. The subject to send to pipeline will obviously be an initial response instance.
- When client invokes the handle method, middlewares are processed in order they were stacked/queued (_First Come First Process basis_) using `Handler::add($middleware)` method.
- Handler can directly return the response back to client or capture the response for further manipulation.

## How to implement?

The `TheWebSolver\Codegarage\Lib\PipelineBridge` seamlessly handles middlewares coming to the Request Handler, piping through the pipeline and getting the response back.

```php
use Closure;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Server\MiddlewareInterface;
use Psr\Http\Server\RequestHandlerInterface;
use Psr\Http\Message\ServerRequestInterface;
use TheWebSolver\Codegarage\Lib\PipeInterface;
use TheWebSolver\Codegarage\Lib\PipelineBridge;


class RequestHandler implements RequestHandlerInterface {
	/** @var array<PipeInterface> */
	protected array $middlewares;

	public function addMiddleware(Closure|MiddlewareInterface $middleware) {
		$this->middlewares[] = PipelineBridge::middlewareToPipe($middleware);
	}

	public function handle( ServerRequestInterface $request ): ResponseInterface {
		// Middleware that uses previous response as required.
		$middleware = function(
			ServerRequestInterface $request,
			RequestHandlerInterface $handler
		) {
			$previousResponse = $request->getAttribute(PipelineBridge::MIDDLEWARE_RESPONSE);

			return '/app/route/' !== $request->getRequestTarget()
                                // Your project Concrete that implements "ResponseInterface".
				? new Response(status: 404)
				: $previousResponse->withStatus(code: 200);
		};

		$middlewares = array(
			...$this->middlewares,
			PipelineBridge::middlewareToPipe($middleware)
		);

		return (new Pipeline())
			->use($request, $this) // Passed to "MiddlewareInterface::process()" method.
			->send(subject: new Response())
			->through(pipes: $middlewares)
			->thenReturn();
	}
}
```