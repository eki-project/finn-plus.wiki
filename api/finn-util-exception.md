# 📦 finn.util.exception

---

FINNError is the base class for all errors.
FINNUserError is a purely user-facing error that has nothing to do with FINNs internals
FINNInternalError is a compiler internal error

Every error should subclass FINNUserError or FINNInternalError

<a id="finn.util.exception.FINNError"></a>

## FINNError Objects

```python
class FINNError(Exception)
```

Base-class for FINN exceptions. Useful to differentiate exceptions while catching.

<a id="finn.util.exception.FINNInternalError"></a>

## FINNInternalError Objects

```python
class FINNInternalError(FINNError)
```

Custom exception class for internal compiler errors

<a id="finn.util.exception.FINNUserError"></a>

## FINNUserError Objects

```python
class FINNUserError(FINNError)
```

Custom exception class which should be used to
print errors without stacktraces if debug is disabled.

<a id="finn.util.exception.FINNConfigurationError"></a>

## FINNConfigurationError Objects

```python
class FINNConfigurationError(FINNUserError)
```

Error emitted when FINN is configured incorrectly

<a id="finn.util.exception.FINNDataflowError"></a>

## FINNDataflowError Objects

```python
class FINNDataflowError(FINNInternalError)
```

Errors regarding the dataflow, dataflow config, step resolution, etc.

<a id="finn.util.hls"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*