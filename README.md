# Al-jabr

Algebra: (from Arabic "al-jabr" meaning "reunion of broken parts")

This library is a core.matrix implementation for Clojure and Clojurescript,
although the focus is on Clojurescript. It provides multidimensional
arrays with cheap views and transposing.

This is a fork of the original [rosejn/aljabr](https://github.com/rosejn/aljabr) with updated
dependencies and [fixed IndexedSeq constructor for clojurescript](https://github.com/rosejn/aljabr/issues/2)

```clj
  org.clojars.sigvesn/aljabr {:mvn/version "0.1.2"}
```

```clj
  [org.clojars.sigvesn/aljabr "0.1.2"]
```

### Open Source History

This project originated as a fork of Karsten Schmidt's
[thi.ng/ndarray](https://github.com/thi-ng/ndarray) library, which is a
Clojure/Clojurescript port of Mikola Lysenko's
[ndarray core](https://github.com/scijs/ndarray) JS library.  It remains under
the same Apache license that ndarray used.
