## How to implement?

The `TheWebSolver\Codegarage\Lib\PipelineBridge` seamlessly handles middlewares coming to the Request Handler, piping through the pipeline and getting the response back.

```php
use Closure;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Server\MiddlewareInterface;
use Psr\Http\Server\RequestHandlerInterface;
use Psr\Http\Message\ServerRequestInterface;
use TheWebSolver\Codegarage\Lib\PipelineBridge;

class RequestHandler implements RequestHandlerInterface {
	/** @var array<Closure|MiddlewareInterface> */
	protected array $middlewares;

	public function addMiddleware(Closure|MiddlewareInterface $middleware) {
		$this->middlewares[] = PipelineBridge::middlewareToPipe($middleware);
	}

	public function handle( ServerRequestInterface $request ): ResponseInterface {
		// Concrete that implements "ResponseInterface".
		$response = new Response();

		// Middleware that uses previous response as required.
		$middleware = function(
			ServerRequestInterface $request,
			RequestHandlerInterface $handler
		) {
			$previousResponse = $request->getAttribute(PipelineBridge::MIDDLEWARE_RESPONSE);

			return '/app/route/' !== $request->getRequestTarget()
				? new Response(status: 404)
				: $previousResponse->withStatus(code: 200);
		};

		$middlewares = array(
			...$this->middlewares,
			PipelineBridge::middlewareToPipe($middleware)
		);

		return (new Pipeline())
			->use($request, $this) // Passed to "MiddlewareInterface::process()" method.
			->send(subject: $response)
			->through(pipes: $middlewares)
			->thenReturn();
	}
}
```