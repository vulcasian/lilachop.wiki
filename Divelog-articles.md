# When writing text

* `CVS up`
* Make sure all sentences start on a new line
* Add links to names `<huck />`
* Look up fish or location names in library.tbl file. In command line: `grep moray library.tbl`
* No superfluous blank lines

E.g.:
```
 <p>
                This was my (<huck />'s) first time seeing the <um_el_faroud /> as a SCUBA
                diver (rather than as a freediver).
                What a difference it was to be able to observe the wreck
                without having to worry about running out of air!
                We explored the ship, saw some <mediterranean_moray_eel />.
</p>
```

* `CVS Commit`

# When pushing to server:

* `ssh pluto`
* `CVS up` (`CVS -q up`)
* `gmake clean`
* `gmake`
* `doas gmake installwww`