# 📦 finn.transformation.fpgadataflow.set\_exec\_mode

---

<a id="finn.transformation.fpgadataflow.set_exec_mode.SetExecMode"></a>

## SetExecMode Objects

```python
class SetExecMode(Transformation)
```

Set attribute exec_mode in all fpgadataflow nodes to specify which
kind of execution should be used ("cppsim" or "rtlsim").
Note that RTL components do not support cppsim. When cppsim is selected
for RTL components, by default the execution of the HW op parent is
executed.

<a id="finn.transformation.fpgadataflow"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*