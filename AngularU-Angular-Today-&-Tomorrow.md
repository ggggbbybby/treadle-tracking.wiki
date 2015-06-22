2015-06-22 11:00
[Summary: Optimize your Development Time with Tools + Types](tinyurl.com/AngularTodayTomorrow)

What to consider throughout app lifecycle
 * tools: es5, es6, TS
 * consider your team (size, experience)
 * code consistency, code guidelines, [angular style guide](http://jpapa.me/ngstyles)
 * maintenance

-- commercial break --

What to consider going forward
 * Use new technologies (ES6, TS) with Angular 1.x, switch to Angular 2 soon as it's available
 * Use shims until browsers + libraries catch up (transpilers!)

TypeScript
 * has types
 * even has strict types & interfaces
 * (holy shit batman)
 * javascript does not enforce typing (because javascript don't care) but your editor and transpiler will catch typing errors.
 * Interfaces injected in constructor via `config:`, for (clean + encapsulated)ness

Transpilers
 * Babel, TC for ES6
 * Typescript Compiler (TSC) for TS

Demos
 * Angular w/Typescript in 20 Minutes(github/DanWhalin)
 * Angular-HotTowel (github/johnpapa)

Beyond
 * Angular 2 & Components & Friends Demo (github/DanWhalin)
 * Use modules with `system.js` to manage modules for browser (compile on deploy, not in browser)
 * Angular 2
   - modules, DI (clean! sparkle!)
   - one way bindings + events within html, gets rid of ng-click/blur directives in code
   - two way bindings, still using ng-model with extra syntatic sugar
   - *ng-for: ng-repeat, but it generates a template for each element in a collection
   - components: inject pretty much any class, avoid factories/providers/services nonsense

