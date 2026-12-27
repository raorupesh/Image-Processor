# Image-Processor: engineering guide

## Business requirements

Users need to preview and export a sequence of image edits without switching applications.

**Required outcome**: Apply edits in the selected order and return an image the browser can display.

**Acceptance scenario**: Rotate a non-square fixture by a quarter turn and apply grayscale. Check swapped dimensions, neutral colors and the response to an unsupported operation.

## Architecture

```mermaid
flowchart LR
    A["Web client"] ==> B["Express upload"] ==> C["Transform validation"] ==> D["Sharp processing"] ==> E["Image response"]
```

**Implementation and design references**: [client](client) · [server/src](server/src) · [docs](docs)

**Design tradeoff**: Decoded images can use much more memory than their upload size. Bound accepted dimensions and avoid retaining user uploads.

## Software development lifecycle

This is a proposed change and release process. The checks below are acceptance criteria, not a historical test report.

1. **Plan**: Record the affected user journey and a reproducible example of the current behavior. Use the acceptance scenario above as the starting point.
2. **Design**: Identify the boundary that changes in the diagram. Describe the input, expected result and failure behavior before changing the implementation.
3. **Build**: Keep the change and its fixture together. Update the linked reference if the observable behavior changes.
4. **Verify**: Build both packages and compare downloaded fixtures by dimensions and decoded pixels, including a malformed input case.
5. **Release and maintain**: Record the revision, environment and observed results. Recheck the acceptance scenario after publication. If it regresses, restore the last verified revision and attach the failing example to the follow-up issue.

## Future enhancements

These proposals are outside the current release commitment.

* **Next**: Add a before and after slider that remains keyboard accessible.
* **Later**: Display estimated output dimensions before processing a chain of edits.

## Reuse

The [MIT license](LICENSE) covers original contributions by Rupeshwar Rao. Other contributors retain their rights. Third-party code, course materials, datasets, media and dependencies remain subject to their respective terms.
