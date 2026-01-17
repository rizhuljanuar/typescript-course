# Wrap Up - Comparison: Inheritance vs Composition dan Inspirasi Framework

## 1. Inti Pembahasan (TL;DR)

Dalam video terakhir ini, instruktur memberikan **wrap-up** untuk seluruh proyek web framework yang telah kita bangun bersama. Ini adalah kesimpulan dan refleksi tentang apa yang telah dipelajari sepanjang course.

**Topik Utama:**
1. **Primary Goal:** Juxtaposition (perbandingan) antara **Inheritance vs Composition** dalam desain software
2. **Framework Completion:** Kita telah membangun working framework dengan Model, Eventing, dan View layers
3. **Historical Context:** Framework yang kita bangun terinspirasi dari **Backbone.js** dan **Marionette.js**
4. **Learning Bonus:** Tanpa disadari, kita telah mengimplementasikan portions dari popular libraries

Instruktur menekankan bahwa tujuan utama bukan hanya membangun framework, tetapi **memahami trade-offs** antara inheritance dan composition melalui practical implementation.

---

## 2. Visualisasi Konsep (Inheritance vs Composition)

### Perbandingan: Inheritance vs Composition

```
┌────────────────────────────────────────────────────────────────────┐
│           INHERITANCE vs COMPOSITION: COMPARISON                   │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  INHERITANCE (Pewarisan)                                          │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  Concept: Child class extends Parent class               │    │
│  │                                                         │    │
│  │  class User extends Model {                            │    │
│  │    // User inherits all Model properties/methods        │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  ✅ PROS:                                               │    │
│  │  - Simple relationship ("is-a")                         │    │
│  │  - Automatic code reuse                                 │    │
│  │  - Easy to understand                                   │    │
│  │  - Type-safe dengan extends                             │    │
│  │                                                         │    │
│  │  ❌ CONS:                                               │    │
│  │  - Tight coupling                                       │    │
│  │  - Fragile base class problem                           │    │
│  │  - Hard to change at runtime                            │    │
│  │  - Diamond problem (multiple inheritance)               │    │
│  │                                                         │    │
│  │  CONTOH DI PROJECT KITA:                                │    │
│  │  - User extends Model                                   │    │
│  │  - UserCollection extends Collection                    │    │
│  │  - UserList extends CollectionView                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  COMPOSITION (Komposisi)                                          │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  Concept: Class contains other classes as properties     │    │
│  │                                                         │    │
│  │  class User {                                          │    │
│  │    private events: Eventing;  // Has-a Eventing         │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  ✅ PROS:                                               │    │
│  │  - Flexible (bisa ganti komponen)                       │    │
│  │  - Loose coupling                                       │    │
│  │  - Easy to change at runtime                            │    │
│  │  - Multiple behavior (multiple composition)             │    │
│  │                                                         │    │
│  │  ❌ CONS:                                               │    │
│  │  - More complex ("has-a" vs "is-a")                     │    │
│  │  - More boilerplate code                                │    │
│  │  - Delegation overhead                                  │    │
│  │  - Harder to understand relationships                   │    │
│  │                                                         │    │
│  │  CONTOH DI PROJECT KITA:                                │    │
│  │  - User has-a Eventing (composition)                    │    │
│  │  - Model has-a Sync (composition)                       │    │
│  │  - View has-a Model (composition)                       │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  HYBRID APPROACH (YANG KITA PAKAI)                               │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  Kita menggabungkan keduanya!                            │    │
│  │                                                         │    │
│  │  // Inheritance untuk "is-a" relationship                │    │
│  │  class User extends Model { }                           │    │
│  │  class UserList extends CollectionView { }               │    │
│  │                                                         │    │
│  │  // Composition untuk "has-a" relationship               │    │
│  │  class User {                                            │    │
│  │    private events: Eventing;  // Composition             │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  // View composition                                     │    │
│  │  class UserEdit extends View {                           │    │
│  │    onRender() {                                          │    │
│  │      // Manually compose nested views                    │    │
│  │      new UserShow(region, model).render();               │    │
│  │    }                                                     │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Framework Architecture: Inheritance + Composition

```
┌────────────────────────────────────────────────────────────────────┐
│         OUR FRAMEWORK: HYBRID INHERITANCE + COMPOSITION           │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  MODEL LAYER                                                       │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  // INHERITANCE: Type hierarchy                          │    │
│  │                                                         │    │
│  │  abstract class Model<T> {                              │    │
│  │    abstract get<K extends keyof T>(key: K): T[K];       │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  class User extends Model<UserProps> {                  │    │
│  │    get<K extends keyof UserProps>(key: K): UserProps[K] {│    │
│  │      return this.data[key];                              │    │
│  │    }                                                     │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  // COMPOSITION: Behavior composition                    │    │
│  │                                                         │    │
│  │  class User extends Model<UserProps> {                  │    │
│  │    private events: Eventing;  ← COMPOSITION!           │    │
│  │    private sync: Sync<UserProps>;  ← COMPOSITION!       │    │
│  │                                                         │    │
│  │    on(eventName: string, callback: Function) {           │    │
│  │      this.events.on(eventName, callback);  ← DELEGATE   │    │
│  │    }                                                     │    │
│  │                                                         │    │
│  │    set(update: UserProps): Promise<void> {               │    │
│  │      return this.sync.save(...);  ← DELEGATE            │    │
│  │    }                                                     │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  VIEW LAYER                                                        │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  // INHERITANCE: View hierarchy                           │    │
│  │                                                         │    │
│  │  abstract class View<T, K> {                            │    │
│  │    abstract template(): string;                          │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  class UserShow extends View<User, UserProps> { }         │    │
│  │  class UserForm extends View<User, UserProps> { }         │    │
│  │  class UserEdit extends View<User, UserProps> { }         │    │
│  │                                                         │    │
│  │  // COMPOSITION: View nesting                             │    │
│  │                                                         │    │
│  │  class UserEdit extends View<User, UserProps> {          │    │
│  │    onRender(): void {                                     │    │
│  │      // Manual composition of nested views                │    │
│  │      new UserShow(                                       │    │
│  │        this.regions['userShow'],  ← Region reference     │    │
│  │        this.model                                        │    │
│  │      ).render();                                         │    │
│  │                                                         │    │
│  │      new UserForm(                                       │    │
│  │        this.regions['userForm'],  ← Region reference     │    │
│  │        this.model                                        │    │
│  │      ).render();                                         │    │
│  │    }                                                     │    │
│  │  }                                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Historical Inspiration: Backbone.js & Marionette.js

```
┌────────────────────────────────────────────────────────────────────┐
│         HISTORICAL INSPIRATION: BACKBONE & MARIONETTE              │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  BACKBONE.JS - Model Layer                                        │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  Inspirasi untuk:                                         │    │
│  │  - Model class dengan get() dan set()                    │    │
│  │  - Event system dengan on() dan trigger()                 │    │
│  │  - Collection class untuk list of models                  │    │
│  │  - fetch() dan save() untuk API calls                    │    │
│  │                                                         │    │
│  │  Backbone.Model:                                         │    │
│  │  - get(attribute) → Get attribute value                 │    │
│  │  - set(attributes) → Set attributes                     │    │
│  │  - fetch() → GET request                                │    │
│  │  - save() → POST/PUT request                            │    │
│  │  - on(event, callback) → Listen to events                │    │
│  │  - trigger(event, data) → Trigger events                 │    │
│  │                                                         │    │
│  │  Backbone.Collection:                                    │    │
│  │  - add(model) → Add model to collection                 │    │
│  │  - remove(model) → Remove model                         │    │
│  │  - fetch() → Fetch all models                           │    │
│  │  - get(id) → Get model by ID                            │    │
│  │                                                         │    │
│  │  ⚠️ Kita mengimplementasikan portions ini!              │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  MARIONETTE.JS - View Layer                                      │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  Inspirasi untuk:                                         │    │
│  │  - View class hierarchy (View, CollectionView)           │    │
│  │  - Regions untuk view nesting                            │    │
│  │  - Template rendering                                    │    │
│  │  - onRender lifecycle hook                               │    │
│  │                                                         │    │
│  │  Marionette.View:                                       │    │
│  │  - template() → Return HTML template                    │    │
│  │  - render() → Render template to DOM                    │    │
│  │  - regions → Define child view regions                  │    │
│  │  - onRender() → Lifecycle hook                          │    │
│  │                                                         │    │
│  │  Marionette.CollectionView:                             │    │
│  │  - renderItem(model) → Render single item               │    │
│  │  - render() → Render entire collection                  │    │
│  │                                                         │    │
│  │  ⚠️ Kita mengimplementasikan portions ini!              │    │
│  └──────────────────────────────────────────────────────────┘    │
│                          │                                         │
│                          ▼                                         │
│  SIMILARITIES:                                                  │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  EVENT SYSTEM:                                           │    │
│  │  - Backbone: on('change', callback)                      │    │
│  │  - Kita: on('change', callback)                          │    │
│  │                                                         │    │
│  │  MODEL METHODS:                                          │    │
│  │  - Backbone: model.get('name'), model.set({name: 'x'})   │    │
│  │  - Kita: model.get('name'), model.set({name: 'x'})       │    │
│  │                                                         │    │
│  │  REGIONS:                                                │    │
│  │  - Marionette: regions: {show: '.show'}                  │    │
│  │  - Kita: regionsMap(): {userShow: '.user-show'}           │    │
│  │                                                         │    │
│  │  COLLECTION VIEW:                                        │    │
│  │  - Marionette: renderItem(model)                         │    │
│  │  - Kita: renderItem(model, itemParent)                    │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

## 3. Penjelasan Detail (Key Takeaways)

### Takeaway 1: Inheritance vs Composition

Instruktur menekankan bahwa **primary goal** dari seluruh proyek ini adalah untuk memahami perbedaan antara inheritance dan composition:

```typescript
/**
 * INHERITANCE: "is-a" relationship
 * 
 * Instruktur: "The primary goal of this entire application was to 
 * really juxtapose approaches of inheritance versus composition."
 */

// Example 1: Model Inheritance
abstract class Model<T> {
  abstract get<K extends keyof T>(key: K): T[K];
  abstract set(update: T): Promise<void>;
}

class User extends Model<UserProps> {
  // User inherits get/set from Model
  get<K extends keyof UserProps>(key: K): UserProps[K] {
    return this.data[key];
  }

  set(update: UserProps): Promise<void> {
    Object.assign(this.data, update);
    this.trigger('change');
    return Promise.resolve();
  }
}

// Usage
const user = new User({ name: 'John', age: 30 });
user.get('name');  // 'John' - inherited method
```

```typescript
/**
 * COMPOSITION: "has-a" relationship
 * 
 * Instruktur: "And I think that during our initial initial pass on 
 * that model section, when we put together like our model and the 
 * user, we got a really good idea of some of the pros and cons of 
 * making use of composition versus inheritance"
 */

// Example 2: Eventing Composition
class Eventing {
  private events: { [key: string]: Function[] } = {};

  on(eventName: string, callback: Function): void {
    if (!this.events[eventName]) {
      this.events[eventName] = [];
    }
    this.events[eventName].push(callback);
  }

  trigger(eventName: string): void {
    const handlers = this.events[eventName];
    if (handlers) {
      handlers.forEach(handler => handler());
    }
  }
}

class User extends Model<UserProps> {
  private events: Eventing;  // COMPOSITION!

  constructor(attributes: UserProps) {
    super();
    this.events = new Eventing();
  }

  on(eventName: string, callback: Function): void {
    this.events.on(eventName, callback);  // DELEGATION
  }

  trigger(eventName: string): void {
    this.events.trigger(eventName);  // DELEGATION
  }

  set(update: UserProps): Promise<void> {
    Object.assign(this.data, update);
    this.trigger('change');  // Use composed Eventing
    return Promise.resolve();
  }
}

// Usage
const user = new User({ name: 'John', age: 30 });
user.on('change', () => console.log('Changed!'));
user.set({ name: 'Jane' });  // Triggers 'change' event
```

**Instruktur's Observation:**
Instruktur mencatat: *"I think that during our initial initial pass on that model section, when we put together like our model and the user, we got a really good idea of some of the pros and cons of making use of composition versus inheritance"*

---

### Takeaway 2: Framework Completion

Instruktur menekankan bahwa bagian View adalah untuk **melengkapi framework**:

```typescript
/**
 * VIEW LAYER: Complete Working Framework
 * 
 * Instruktur: "Everything around the view stuff. Well, that was really 
 * just to kind of complete this framework and say, Hey, we've got 
 * something here that actually works."
 */

// Complete Framework Stack:

// 1. Model Layer (Inheritance + Composition)
abstract class Model<T> { }
class User extends Model<UserProps> { }
class UserCollection extends Collection<User, UserProps> { }

// 2. Eventing Layer (Composition)
class Eventing { }
class Sync { }

// 3. View Layer (Inheritance + Composition)
abstract class View<T, K> { }
class UserShow extends View<User, UserProps> { }
class UserForm extends View<User, UserProps> { }
class UserEdit extends View<User, UserProps> { }  // Container
abstract class CollectionView<T, K> { }
class UserList extends CollectionView<User, any> { }

// 4. Integration
const user = User.buildUser({ name: 'John', age: 30 });
const userEdit = new UserEdit(root, user);
userEdit.render();  // ← Working framework!
```

**Instruktur's Note:**
Instruktur berkata: *"So hopefully during that model section, you really learn something during that process."*

---

### Takeaway 3: Historical Inspiration - Backbone.js

Instruktur mengungkapkan bahwa framework yang kita bangun terinspirasi dari **Backbone.js**:

```typescript
/**
 * BACKBONE.JS INSPIRATION
 * 
 * Instruktur: "So really the inspiration for a lot of the styles that 
 * you see inside of here and a lot of the conventions come from two 
 * very popular libraries or what used to be popular, one library called 
 * Marionette JS and another one called Backbone Jazz."
 */

// Backbone.js Features yang Kita Implementasikan:

// 1. EVENT SYSTEM
// Backbone:
// model.on('change', callback);
// model.trigger('change', data);

// Kita:
class Eventing {
  on(eventName: string, callback: Function): void { }
  trigger(eventName: string): void { }
}

// 2. MODEL METHODS
// Backbone:
// model.get('name');
// model.set({ name: 'John' });
// model.fetch();
// model.save();

// Kita:
class User extends Model<UserProps> {
  get<K extends keyof UserProps>(key: K): UserProps[K] { }
  set(update: UserProps): Promise<void> { }
  fetch(): Promise<void> { }
  save(): Promise<void> { }
}

// 3. COLLECTION
// Backbone:
// collection.fetch();
// collection.models;
// collection.add(model);
// collection.get(id);

// Kita:
class Collection<T extends Model<any>> {
  fetch(): Promise<void> { }
  models: T[] = [];
  add(model: T): void { }
  get(id: number): T | undefined { }
}
```

**Instruktur's Explanation:**
Instruktur berkata: *"And you might notice that, hey, there's an event section and there's like some methods, something called on and we can use on to trigger some kind of like event callback. There's also a trigger method right here that we use to trigger an event. And then inside of backbone, there's also some model class with methods like get and set and fetch and sync to and save. So a lot of these things probably seem really familiar."*

Dan: *"So believe it or not, you really have implemented some portion of these different libraries. A lot of the inspiration for all the model level stuff came from backbone"*

---

### Takeaway 4: Historical Inspiration - Marionette.js

Instruktur juga mengungkapkan inspirasi dari **Marionette.js**:

```typescript
/**
 * MARIONETTE.JS INSPIRATION
 * 
 * Instruktur: "And a lot of inspiration for all the Vue class stuff 
 * that we put together comes from marionette. Just, you know, 
 * marionette is kind of like an additional framework that sits on 
 * top of backbone."
 */

// Marionette.js Features yang Kita Implementasikan:

// 1. VIEW CLASS
// Marionette:
// class MyView extends Marionette.View {
//   template() { return '<div></div>'; }
//   render() { /* render template */ }
//   onRender() { /* lifecycle hook */ }
// }

// Kita:
abstract class View<T, K> {
  abstract template(): string;
  render(): void { }
  onRender(): void { }  // Lifecycle hook
}

// 2. REGIONS
// Marionette:
// class MyView extends Marionette.View {
//   regions: {
//     show: '.show',
//     form: '.form'
//   }
// }

// Kita:
class UserEdit extends View<User, UserProps> {
  regionsMap(): { [key: string]: string } {
    return {
      userShow: '.user-show',
      userForm: '.user-form'
    };
  }
}

// 3. COLLECTION VIEW
// Marionette:
// class MyCollectionView extends Marionette.CollectionView {
//   renderItem(model) {
//     return new MyView({ model });
//   }
// }

// Kita:
abstract class CollectionView<T, K> {
  abstract renderItem(model: T, itemParent: Element): void;
  render(): void { }
}
```

**Instruktur's Explanation:**
Instruktur menunjukkan dokumentasi Marionette: *"If I go to the documentation on marionette, you're going to see some really familiar terms over here on the left hand side. So here's like a class view. Yeah, sounds pretty familiar. And a collection of you right here. Yep. Sounds pretty familiar as well."*

Dan tentang regions: *"So inside, if you're going to search for like regions... as you can see the entire ID of like all that region stuff comes from the idea of marionette regions which are used to handle child views and essentially nest one view inside of another. And you can actually see in the documentation right here they use two kind of similar setup right here where they've got the name of the region and then a selector for the HTML element."*

---

### Takeaway 5: Learning Bonus

Instruktur menekankan bahwa ini adalah **bonus learning**:

```typescript
/**
 * LEARNING BONUS: Framework Understanding
 * 
 * Instruktur: "So just thought you might find it interesting that 
 * going through this entire process, you actually kind of now know 
 * to some degree backbone. JS And Marinette because hey, more or 
 * less you have or put together or implemented some portion of 
 * these frameworks."
 */

// Tanpa disadari, kita telah belajar:
// 1. Backbone.js patterns (Model, Collection, Events)
// 2. Marionette.js patterns (View, Regions, CollectionView)
// 3. Framework design (Inheritance + Composition)
// 4. DOM manipulation (Rendering, Templates)
// 5. State management (Events, Re-renders)
// 6. API integration (Fetch, Save, Sync)

// Instruktur: "So I hope that's at least a little bonus if you 
// found this section to be really challenging, at least you know 
// how these things are really put together behind the scenes."
```

**Instruktur's Encouragement:**
Instruktur berkata: *"So I hope that's at least a little bonus if you found this section to be really challenging, at least you know how these things are really put together behind the scenes."*

---

## 4. Bedah Kode & Comparison

### Comparison: Our Framework vs Backbone.js

```
┌────────────────────────────────────────────────────────────────────┐
│         OUR FRAMEWORK vs BACKBONE.JS: COMPARISON                   │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  EVENT SYSTEM                                                      │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  BACKBONE.JS:                                           │    │
│  │  model.on('change', callback);                          │    │
│  │  model.trigger('change', data);                         │    │
│  │                                                         │    │
│  │  OUR FRAMEWORK:                                         │    │
│  │  user.on('change', callback);                           │    │
│  │  user.trigger('change');                                │    │
│  │                                                         │    │
│  │  SIMILARITY: ✅ Same pattern                            │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  MODEL METHODS                                                    │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  BACKBONE.JS:                                           │    │
│  │  model.get('name')  → Get attribute                     │    │
│  │  model.set({ name: 'John' })  → Set attributes          │    │
│  │  model.fetch()  → GET request                           │    │
│  │  model.save()  → POST/PUT request                       │    │
│  │                                                         │    │
│  │  OUR FRAMEWORK:                                         │    │
│  │  user.get('name')  → Get property                       │    │
│  │  user.set({ name: 'John' })  → Set properties           │    │
│  │  user.fetch()  → GET request                            │    │
│  │  user.save()  → POST/PUT request                        │    │
│  │                                                         │    │
│  │  SIMILARITY: ✅ Same method names and patterns          │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  COLLECTION                                                       │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  BACKBONE.JS:                                           │    │
│  │  collection.fetch()  → Fetch all models                 │    │
│  │  collection.models  → Array of models                   │    │
│  │  collection.add(model)  → Add model                     │    │
│  │  collection.get(id)  → Get model by ID                  │    │
│  │                                                         │    │
│  │  OUR FRAMEWORK:                                         │    │
│  │  collection.fetch()  → Fetch all models                 │    │
│  │  collection.models  → Array of models                   │    │
│  │  collection.add(model)  → Add model                     │    │
│  │  collection.get(id)  → Get model by ID                  │    │
│  │                                                         │    │
│  │  SIMILARITY: ✅ Same API                                │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### Comparison: Our Framework vs Marionette.js

```
┌────────────────────────────────────────────────────────────────────┐
│         OUR FRAMEWORK vs MARIONETTE.JS: COMPARISON                │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  VIEW CLASS                                                        │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  MARIONETTE.JS:                                         │    │
│  │  class MyView extends Marionette.View {                  │    │
│  │    template() {                                         │    │
│  │      return '<div></div>';                               │    │
│  │    }                                                    │    │
│  │    render() { /* render template */ }                   │    │
│  │    onRender() { /* lifecycle hook */ }                  │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  OUR FRAMEWORK:                                         │    │
│  │  abstract class View<T, K> {                            │    │
│  │    abstract template(): string;                          │    │
│  │    render(): void { /* render template */ }              │    │
│  │    onRender(): void { /* lifecycle hook */ }             │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  SIMILARITY: ✅ Same structure and lifecycle             │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  REGIONS                                                          │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  MARIONETTE.JS:                                         │    │
│  │  class MyView extends Marionette.View {                  │    │
│  │    regions: {                                           │    │
│  │      show: '.show',                                     │    │
│  │      form: '.form'                                      │    │
│  │    }                                                    │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  OUR FRAMEWORK:                                         │    │
│  │  class UserEdit extends View<User, UserProps> {          │    │
│  │    regionsMap(): { [key: string]: string } {             │    │
│  │      return {                                            │    │
│  │        userShow: '.user-show',                           │    │
│  │        userForm: '.user-form'                            │    │
│  │      };                                                  │    │
│  │    }                                                     │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  SIMILARITY: ✅ Same concept (name + selector)          │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  COLLECTION VIEW                                                  │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  MARIONETTE.JS:                                         │    │
│  │  class MyCollectionView extends Marionette.CollectionView {│    │
│  │    renderItem(model) {                                  │    │
│  │      return new MyView({ model });                       │    │
│  │    }                                                    │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  OUR FRAMEWORK:                                         │    │
│  │  abstract class CollectionView<T, K> {                  │    │
│  │    abstract renderItem(model: T, itemParent: Element): void;│    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  class UserList extends CollectionView<User, any> {     │    │
│  │    renderItem(model: User, itemParent: Element): void {  │    │
│  │      new UserShow(itemParent, model).render();           │    │
│  │    }                                                     │    │
│  │  }                                                      │    │
│  │                                                         │    │
│  │  SIMILARITY: ✅ Same pattern (renderItem abstract method)│    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

## 5. Kesimpulan

**Apa yang Kita Pelajari:**

1. **Inheritance vs Composition:** Memahami trade-offs antara kedua approach melalui practical implementation
2. **Framework Design:** Bagaimana mendesain framework yang working dengan kombinasi inheritance dan composition
3. **Historical Context:** Framework modern seperti React/Vue berakar dari Backbone.js dan Marionette.js
4. **Learning Bonus:** Tanpa disadari, kita telah belajar patterns dari popular libraries

**Primary Goal Achievement:**

✅ **Juxtaposition:** Kita telah melihat langsung perbedaan inheritance vs composition
✅ **Model Section:** Composition untuk Eventing dan Sync
✅ **View Section:** Inheritance untuk View hierarchy
✅ **Hybrid Approach:** Menggabungkan kedua teknik secara efektif
✅ **Working Framework:** Complete, functional framework dengan semua features

**Framework Features yang Kita Bangun:**

✅ **Model Layer:**
- Generic Model class dengan get/set
- Eventing system untuk change notifications
- Sync untuk API calls (fetch/save)
- Collection untuk list management

✅ **View Layer:**
- Abstract View class dengan template method
- Regions untuk view nesting
- Lifecycle hooks (onRender)
- CollectionView untuk rendering lists

✅ **Integration:**
- Model-View binding
- Automatic re-renders on changes
- Event-driven architecture

**Historical Inspirations:**

📚 **Backbone.js:**
- Model dengan get/set/fetch/save
- Event system dengan on/trigger
- Collection untuk list management

📚 **Marionette.js:**
- View class hierarchy
- Regions untuk nesting
- CollectionView untuk lists
- Template rendering

**Instruktur's Final Thoughts:**

Instruktur mengakhiri dengan: *"So I hope you enjoyed this application. We still have a lot more to cover in the world of TypeScript. So let's take a quick pause right here and we'll continue in the next video."*

Ini menandakan:
- ✅ Proyek web framework selesai
- ✅ Kita telah membangun working framework
- ✅ Memahami inheritance vs composition
- ✅ Belajar patterns dari Backbone/Marionette
- 📚 Masih banyak lagi TypeScript yang akan dibahas

**Selamat!** 🎉

Kita telah menyelesaikan **seluruh proyek web framework** yang kompleks dan comprehensive. Ini adalah achievement yang besar!

---

## Referensi Tambahan (TypeScript - Context7)

### 1. Inheritance vs Composition

```typescript
// Inheritance: "is-a" relationship
// Source: TypeScript OOP patterns

class Animal {
  move(): void {
    console.log('Moving');
  }
}

class Dog extends Animal {
  bark(): void {
    console.log('Barking');
  }
}

// Composition: "has-a" relationship
class Engine {
  start(): void {
    console.log('Engine started');
  }
}

class Car {
  private engine: Engine;  // Composition

  constructor() {
    this.engine = new Engine();
  }

  drive(): void {
    this.engine.start();
    console.log('Car moving');
  }
}
```

### 2. Hybrid Approach

```typescript
// Combining inheritance and composition
// Source: Design patterns

abstract class View<T> {
  abstract template(): string;
  render(): void { }
}

class Eventing {
  on(event: string, callback: Function): void { }
  trigger(event: string): void { }
}

class UserEdit extends View<User> {
  private events: Eventing;  // Composition

  constructor() {
    super();
    this.events = new Eventing();
  }

  template(): string {
    return '<div>User Edit</div>';
  }
}
```

### 3. Generic Constraints

```typescript
// Generic type constraints
// Source: TypeScript generics

class Collection<T extends Model<any>> {
  models: T[] = [];

  add(model: T): void {
    this.models.push(model);
  }

  get(id: number): T | undefined {
    return this.models.find(m => m.get('id') === id);
  }
}

class User extends Model<UserProps> { }

// T akan dikonstrain sebagai Model atau subclass-nya
const userCollection = new Collection<User>();
```

### 4. Abstract Classes

```typescript
// Abstract classes untuk framework design
// Source: TypeScript OOP

abstract class View<T, K> {
  abstract template(): string;
  abstract renderItem(model: T, parent: Element): void;

  render(): void {
    // Common rendering logic
  }

  onRender(): void {
    // Optional lifecycle hook
  }
}

// Child class must implement abstract members
class UserList extends View<User, UserProps> {
  template(): string {
    return '<div></div>';
  }

  renderItem(model: User, parent: Element): void {
    new UserShow(parent, model).render();
  }
}
```

### 5. Delegation Pattern

```typescript
// Delegation pattern untuk composition
// Source: Design patterns

class Eventing {
  on(event: string, callback: Function): void {
    // Event handling logic
  }

  trigger(event: string): void {
    // Event triggering logic
  }
}

class User {
  private events: Eventing;

  on(event: string, callback: Function): void {
    // Delegate to Eventing
    this.events.on(event, callback);
  }

  trigger(event: string): void {
    // Delegate to Eventing
    this.events.trigger(event);
  }
}
```
