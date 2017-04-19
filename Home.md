Welcome to the manticore wiki!

* [Learn about Manticore basics](http://slides.com/jpsmith/let-s-learn-some-manticore)
* [View the HTML API docs](https://www.dropbox.com/s/c36bofty0r2t4bz/manticore-html-docs.zip?dl=0) (temporary location)

## Reversing and Exploitation Challenges

| Challenge | Example Solve | Origin |
| --------- | ------ | ------------- |
| [multiple-styles](https://github.com/trailofbits/manticore/blob/master/examples/linux/binaries/multiple-styles) | [Writeup](https://gist.github.com/ehennenfent/a5ad9746615d1490c618a88b98769c10) |  UIUC Class |

## FAQ

### How does Manticore compare to angr?

Manticore is simpler. It has a smaller codebase, fewer dependencies and features, and an easier learning curve. If you come from a reverse engineering or exploitation background, you may find Manticore intuitive due to its lack of intermediate representation and overall emphasis on staying close to machine abstractions.

### Was Manticore part of the Trail of Bits CRS?

Not exactly. The [Trail of Bits CRS](https://blog.trailofbits.com/2015/07/15/how-we-fared-in-the-cyber-grand-challenge/) used [FrankenPSE](https://blog.trailofbits.com/2016/08/02/engineering-solutions-to-hard-program-analysis-problems/) to provide its binary symbolic execution capabilities. FrankenPSE and Manticore share the same heritage: [PySymEmu](https://github.com/feliam/pysymemu). The difference between the two stems for their respective use-cases.

Manticore is designed so an expert user can guide it, and therefore supports flexible APIs that help its users achieve specific goals. Manticore also supports more architectures and binary file formats.

FrankenPSE was designed to tightly integrate with the Trail of Bits CRS. This includes sharing the same program snapshot representation as the [GRR fuzzer](https://github.com/trailofbits/grr). FrankenPSE is also x86-only and uses [microx](https://github.com/trailofbits/microx), a lightweight, single-instruction x86 instruction JIT executor.

### Why do you require pip 7.1.0?

We need to use the `--no-binary` flag to workaround a [known issue](https://github.com/aquynh/capstone/issues/445) in Capstone, and that feature is only available in pip 7.1.0 or higher. You may be able to use a lower version of pip by using the `--no-use-wheel` flag instead.