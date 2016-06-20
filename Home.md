Thoughts about refactoring
--------------------------

I'm thinking about open pull requests and open issues in the original [Beatbox](https://github.com/superfell/Beatbox/) and their common circumstances and what is problematic to extend. I think that there are complicated relationships between these three complicated parts of code:
  - **A) Salesforce SOAP** API up to creating the envelope. That is very good solved and probably easy extensible if Salesforce will add something new.
  - **B) Network** connection; issues: timeouts, adding custom headers, proxy, retry on broken connection. Only the ground is implemented and users can not extend it usually even if they understand.
  - **C) Authenticated session**

An effective reauthentication is not possible with SOAP API, because `sessionId` is a part of XML. It is better to test the connection and the session before the request if it starts after a long delay. The watch-dog can be a part of an middleware. It would be too complicated to add it in `Client.__getattr__`. It doesn't need to be a part of Beatbox, even the password doesn't need to be saved inside.

Classes: There are
- many classes related to data (A) - without problems
- SoapEnvelope class with `post` method that does everything related to network (except to create and close connection). Envelope class also should not do it.
- classes responsible for writing envelope of LoginRequest
- Client class that contains the public interface plus mixed data of all three spheres. (batchSize, ), (__conn, timeout), (__serverUrl, sessionId)

The post method has a minimum additional information if there is a problem with network, to resolve it.

How could additional headers be implemented? (e.g. `AllowFieldTruncationHeader` that allows to truncate long data without warning.) This should be possible to be changed only under control of code that needs it, but never kept globally by mistake, e.g. if a code raises exception before return to the original state back. Some headers are also supported only some some types of call. It is useful if a modified status can be temporarily created, but the connection status should be shared mutually between the normal context and a nested context.

    svc.using(additional_headers=...).update(...)  # with that headers
    svc.query(...)   # without headers

Additional headers are used similarly to batchSize or batchSize can be in headers.

If a connection had broken and was reconnected, the connection info should be updated also in the original Client status. (change the mutable not assign new) It is not easy/possible to share such status info that is currently stored by primitive immutable objects like number or string and it is also not sane to share a complete parent status. It is better to wrap the connection by a class an to use it as a connection factory.

    class Client(object):
        def __init__(self, net_factory=NetSf):
           # the names can be also soap_factory, net_factory, aut_factory but it is too long
            self._net = net() if net else None
            ...

        def using(self, headers):
            copy = Client(None)
            copy.__dict__ = self.__dict__.copy()
            copy.headers = headers
           
(Excuse that I modified so many lines in the PR for Python 3. It could be much less. I was driven by pedantic If I compared my code to Beatbox3 on PyPI it was mostly very similar except white space.)