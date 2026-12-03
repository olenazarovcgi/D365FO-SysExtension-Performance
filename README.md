# D365FO SysExtension Performance

Two proposed optimizations for `SysExtAppClassReflectionCacheBuilder::buildReflectionMapFromDictionary()` in Microsoft Dynamics 365 Finance and Operations.

Full article: [D365FO: Building the SysExtension reflection map five times faster](https://sashanazarov.blogspot.com/2026/12/d365fo-sysextension-performance.html)

## Test environment

- **Application version:** 10.0.49 (10.0.2790.74)
- **Platform version:** Update 73 (7.0.8199.48)

## Performance results

| Algorithm | First execution after AOS restart | Warm median |
|---|---:|---:|
| V1 – SysDictClass (standard algorithm) | 7,057 ms | 2,285 ms |
| V2 – DictClass | 5,689 ms | 1,175 ms |
| V4e – Metadata API | 2,008 ms | 446 ms |

The metadata-based implementation is **3.51x faster after AOS restart and 5.12x faster when warm**.

![Performance comparison](SysExtension_Performance_Comparison.png)

## Implementation

- **V1:** Reproduction of the current standard dictionary-based algorithm.
- **V2:** Replaces SysDictClass with DictClass, eliminating unnecessary initialization overhead.
- **V4e:** Uses MetadataSupport::GetAllClasses() and direct interface declarations instead of traversing the entire runtime dictionary.

## Reproduce the results

1. Download the three AOT XML classes.
2. Add them to a development model and compile.
3. Restart the AOS.
4. Execute SysExtensionReflectionDemoV1.
5. Restart the AOS and execute SysExtensionReflectionDemoV2.
6. Restart the AOS and execute SysExtensionReflectionDemoV4e.

Each runnable class performs four independent map constructions and reports the execution times in the Infolog.

## Correctness verification

After the timed executions, each class invokes the actual Microsoft reflection map builder and compares all four constructed maps against its output.

All twelve comparisons passed in the tested environment, including exact interface keys, implementing class IDs and packed-list order.

## Scope

This is a performance demonstration intended for isolated development environments, not a production customization.

No standard Microsoft objects are modified. The proposed optimizations require implementation and broader compatibility validation by Microsoft.

## Author

Oleksandr (Sasha) Nazarov

Blog: https://sashanazarov.blogspot.com/
