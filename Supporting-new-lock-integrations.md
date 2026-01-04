# Supporting New Lock Integrations

> **Note:** This page has been replaced by comprehensive developer documentation.
> See [[Development-Guide]] for the full guide.

## Quick Links

- [[Development-Guide]] - Architecture overview and getting started
- [[Adding-a-Provider]] - Step-by-step tutorial for adding a new lock integration
- [[Provider-State-Management]] - Details on poll vs push modes and state management

## Quick Summary

To add support for a new lock integration:

1. Create a new provider module in `custom_components/lock_code_manager/providers/`
2. Subclass `BaseLock` and implement required methods
3. Register the provider in `providers/__init__.py`
4. Update the README and `manifest.json`
5. Submit a PR

See [[Adding-a-Provider]] for detailed instructions with code examples.
