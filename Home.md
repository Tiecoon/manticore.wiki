Welcome to the manticore wiki!

## Documentation

* [Learn about Manticore basics](http://slides.com/jpsmith/let-s-learn-some-manticore)
* [View the HTML API docs](https://www.dropbox.com/s/c36bofty0r2t4bz/manticore-html-docs.zip?dl=0) (temporary location)

## Examples

Explore the [examples](https://github.com/trailofbits/manticore/tree/master/examples) directory to find sample binaries and scripts that demonstrate the API. For example, the [introduce_symbolic_bytes.py](/examples/script/introduce_symbolic_bytes.py) script demonstrates how to use the API for taint analysis.

Writing a solver for the [multiple-styles](https://github.com/trailofbits/manticore/blob/master/examples/linux/binaries/multiple-styles) binary will teach you a lot about the features of Manticore. We recommend reviewing a writeup for it that uses both [symbolic execution](https://gist.github.com/ehennenfent/a5ad9746615d1490c618a88b98769c10#file-2multiple_styles_symbolic_solve-py) and [binary instrumentation](https://gist.github.com/ehennenfent/a5ad9746615d1490c618a88b98769c10#file-1multiple_styles_concrete_solve-py).

We love when our users contribute new examples of their own. Please consider making a PR or simply letting our development team know if you write one. We're happy to offer bounties from stickers to [mugs](https://twitter.com/trailofbits/status/849988694526365698) to [cash](https://www.bountysource.com/teams/trailofbits) for them.

## FAQ

### How does Manticore compare to angr?

Manticore is simpler. It has a smaller codebase, fewer dependencies and features, and an easier learning curve. If you come from a reverse engineering or exploitation background, you may find Manticore intuitive due to its lack of intermediate representation and overall emphasis on staying close to machine abstractions.

### Was Manticore part of the Trail of Bits CRS?

Not exactly. The [Trail of Bits CRS](https://blog.trailofbits.com/2015/07/15/how-we-fared-in-the-cyber-grand-challenge/) used [FrankenPSE](https://blog.trailofbits.com/2016/08/02/engineering-solutions-to-hard-program-analysis-problems/) to provide its binary symbolic execution capabilities. FrankenPSE and Manticore share the same heritage: [PySymEmu](https://github.com/feliam/pysymemu). The difference between the two stems for their respective use-cases.

Manticore is designed so an expert user can guide it, and therefore supports flexible APIs that help its users achieve specific goals. Manticore also supports more architectures and binary file formats.

FrankenPSE was designed to tightly integrate with the Trail of Bits CRS. This includes sharing the same program snapshot representation as the [GRR fuzzer](https://github.com/trailofbits/grr). FrankenPSE is also x86-only and uses [microx](https://github.com/trailofbits/microx), a lightweight, single-instruction x86 instruction JIT executor.

### Why does Manticore require pip 7.1.0?

We need to use the `--no-binary` flag to workaround a [known issue](https://github.com/aquynh/capstone/issues/445) in Capstone, and that feature is only available in pip 7.1.0 or higher. You may be able to use a lower version of pip by using the `--no-use-wheel` flag instead.

### "ImportError: ERROR: fail to load the dynamic library."

You got an error running Manticore and it looks something like this:

```
  File "/root/.virtualenvs/manticore/local/lib/python2.7/site-packages/manticore/core/cpu/abstractcpu.py", line 1, in <module>
    from capstone import *
  File "/root/.virtualenvs/manticore/local/lib/python2.7/site-packages/capstone/__init__.py", line 230, in <module>
    raise ImportError("ERROR: fail to load the dynamic library.")
ImportError: ERROR: fail to load the dynamic library.
```

You got caught by a [known issue](https://github.com/aquynh/capstone/issues/445) in capstone. Try reinstalling capstone with the --no-binary flag.

### "Running setup.py install for Manticore ... error"

You got an error installing Manticore with pip. It may have given you an error like this one:

```
Command "/root/.virtualenvs/manticore/bin/python -u -c "import setuptools, tokenize;__file__='/tmp/pip-YEEmdY-build/setup.py';f=getattr(tokenize, 'open', open)(__file__);code=f.read().replace('\r\n', '\n');f.close();exec(compile(code, __file__, 'exec'))" install --record /tmp/pip-6t6cfO-record/install-record.txt --single-version-externally-managed --compile --install-headers /root/.virtualenvs/manticore/include/site/python2.7/Manticore" failed with error code -9 in /tmp/pip-YEEmdY-build/
```

Upgrade `pip` and run it again. ¯\_(ツ)_/¯