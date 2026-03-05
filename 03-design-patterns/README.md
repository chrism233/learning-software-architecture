# Design Patterns (Gang of Four)

**Master the 23 classic design patterns and know when to apply them**

Design patterns are reusable solutions to commonly occurring problems in software design. Understanding these patterns is essential for staff-level engineers.

## 🎯 What You'll Learn

- **23 GoF patterns** organized by category
- **When to use** each pattern (and when not to)
- **Real-world examples** in modern TypeScript
- **Pattern combinations** for complex scenarios
- **Anti-patterns** and over-engineering warnings

## 📚 Pattern Categories

### Creational Patterns (5)
Deal with object creation mechanisms

### Structural Patterns (7)
Deal with object composition and relationships

### Behavioral Patterns (11)
Deal with communication between objects

---

## 🏗️ CREATIONAL PATTERNS

### 1. Factory Method
**Problem**: Need to create objects without specifying exact class

**Solution**: Define interface for creating objects, let subclasses decide which class to instantiate

```typescript
// Product interface
interface Logger {
  log(message: string): void;
}

// Concrete products
class ConsoleLogger implements Logger {
  log(message: string): void {
    console.log(`[CONSOLE] ${message}`);
  }
}

class FileLogger implements Logger {
  log(message: string): void {
    fs.appendFileSync('app.log', `${message}\n`);
  }
}

// Creator
abstract class Application {
  abstract createLogger(): Logger;
  
  run(): void {
    const logger = this.createLogger();
    logger.log('Application started');
  }
}

// Concrete creators
class DevelopmentApp extends Application {
  createLogger(): Logger {
    return new ConsoleLogger();
  }
}

class ProductionApp extends Application {
  createLogger(): Logger {
    return new FileLogger();
  }
}

// Usage
const app = process.env.NODE_ENV === 'production' 
  ? new ProductionApp() 
  : new DevelopmentApp();
app.run();
```

**When to Use**: Different object types based on configuration/environment

---

### 2. Abstract Factory
**Problem**: Need to create families of related objects

**Solution**: Provide interface for creating families without specifying concrete classes

```typescript
// Abstract products
interface Button {
  render(): void;
}

interface Checkbox {
  render(): void;
}

// Abstract factory
interface UIFactory {
  createButton(): Button;
  createCheckbox(): Checkbox;
}

// Concrete products - Windows
class WindowsButton implements Button {
  render(): void {
    console.log('Render Windows button');
  }
}

class WindowsCheckbox implements Checkbox {
  render(): void {
    console.log('Render Windows checkbox');
  }
}

// Concrete products - Mac
class MacButton implements Button {
  render(): void {
    console.log('Render Mac button');
  }
}

class MacCheckbox implements Checkbox {
  render(): void {
    console.log('Render Mac checkbox');
  }
}

// Concrete factories
class WindowsFactory implements UIFactory {
  createButton(): Button {
    return new WindowsButton();
  }
  createCheckbox(): Checkbox {
    return new WindowsCheckbox();
  }
}

class MacFactory implements UIFactory {
  createButton(): Button {
    return new MacButton();
  }
  createCheckbox(): Checkbox {
    return new MacCheckbox();
  }
}

// Client code
class Application {
  constructor(private factory: UIFactory) {}
  
  render(): void {
    const button = this.factory.createButton();
    const checkbox = this.factory.createCheckbox();
    button.render();
    checkbox.render();
  }
}

// Usage
const os = detectOS();
const factory = os === 'Windows' ? new WindowsFactory() : new MacFactory();
const app = new Application(factory);
app.render();
```

**When to Use**: Multiple product families that should work together

---

### 3. Builder
**Problem**: Complex object construction with many optional parameters

**Solution**: Separate construction from representation, build step by step

```typescript
class Pizza {
  constructor(
    public size: string,
    public cheese: boolean,
    public pepperoni: boolean,
    public bacon: boolean,
    public mushrooms: boolean,
    public olives: boolean
  ) {}
}

// Builder
class PizzaBuilder {
  private size: string = 'medium';
  private cheese: boolean = true;
  private pepperoni: boolean = false;
  private bacon: boolean = false;
  private mushrooms: boolean = false;
  private olives: boolean = false;
  
  setSize(size: string): this {
    this.size = size;
    return this;
  }
  
  addPepperoni(): this {
    this.pepperoni = true;
    return this;
  }
  
  addBacon(): this {
    this.bacon = true;
    return this;
  }
  
  addMushrooms(): this {
    this.mushrooms = true;
    return this;
  }
  
  addOlives(): this {
    this.olives = true;
    return this;
  }
  
  build(): Pizza {
    return new Pizza(
      this.size,
      this.cheese,
      this.pepperoni,
      this.bacon,
      this.mushrooms,
      this.olives
    );
  }
}

// Usage
const pizza = new PizzaBuilder()
  .setSize('large')
  .addPepperoni()
  .addMushrooms()
  .build();

// With director (optional)
class PizzaDirector {
  static makeVeggie(): Pizza {
    return new PizzaBuilder()
      .addMushrooms()
      .addOlives()
      .build();
  }
  
  static makeMeatLovers(): Pizza {
    return new PizzaBuilder()
      .setSize('large')
      .addPepperoni()
      .addBacon()
      .build();
  }
}
```

**When to Use**: Objects with many optional parameters, complex construction logic

---

### 4. Prototype
**Problem**: Creating objects is expensive, need to copy existing instances

**Solution**: Clone existing objects instead of creating new ones

```typescript
interface Cloneable {
  clone(): this;
}

class Document implements Cloneable {
  constructor(
    public title: string,
    public content: string,
    private metadata: Map<string, any> = new Map()
  ) {}
  
  clone(): this {
    // Deep clone
    const cloned = new Document(
      this.title,
      this.content,
      new Map(this.metadata)
    );
    return cloned as this;
  }
  
  setMetadata(key: string, value: any): void {
    this.metadata.set(key, value);
  }
}

// Usage
const original = new Document('Report', 'Content here');
original.setMetadata('author', 'John');

const copy = original.clone();
copy.title = 'Report Copy';
copy.setMetadata('author', 'Jane');

// Original unchanged
console.log(original.title); // 'Report'
```

**When to Use**: Object creation is expensive, need to create many similar objects

---

### 5. Singleton
**Problem**: Ensure only one instance of a class exists

**Solution**: Private constructor, static instance getter

```typescript
class Database {
  private static instance: Database;
  private connection: any;
  
  private constructor() {
    // Private constructor prevents direct instantiation
    this.connection = this.createConnection();
  }
  
  static getInstance(): Database {
    if (!Database.instance) {
      Database.instance = new Database();
    }
    return Database.instance;
  }
  
  private createConnection(): any {
    console.log('Creating database connection');
    return { /* connection object */ };
  }
  
  query(sql: string): any {
    return this.connection.execute(sql);
  }
}

// Usage
const db1 = Database.getInstance();
const db2 = Database.getInstance();
console.log(db1 === db2); // true

// ❌ Can't do this:
// const db = new Database(); // Error: constructor is private
```

**⚠️ Warning**: Singleton is controversial. Consider dependency injection instead.

**When to Use**: Shared resource (config, connection pool), truly need single instance

---

## 🔗 STRUCTURAL PATTERNS

### 6. Adapter
**Problem**: Incompatible interfaces need to work together

**Solution**: Wrapper that translates interface

```typescript
// Existing interface we need
interface MediaPlayer {
  play(filename: string): void;
}

// Third-party library with different interface
class AdvancedMediaPlayer {
  playMp4(filename: string): void {
    console.log(`Playing MP4: ${filename}`);
  }
  
  playVlc(filename: string): void {
    console.log(`Playing VLC: ${filename}`);
  }
}

// Adapter
class MediaAdapter implements MediaPlayer {
  constructor(private advancedPlayer: AdvancedMediaPlayer) {}
  
  play(filename: string): void {
    if (filename.endsWith('.mp4')) {
      this.advancedPlayer.playMp4(filename);
    } else if (filename.endsWith('.vlc')) {
      this.advancedPlayer.playVlc(filename);
    }
  }
}

// Client code
class AudioPlayer implements MediaPlayer {
  play(filename: string): void {
    if (filename.endsWith('.mp3')) {
      console.log(`Playing MP3: ${filename}`);
    } else {
      // Use adapter for other formats
      const adapter = new MediaAdapter(new AdvancedMediaPlayer());
      adapter.play(filename);
    }
  }
}

// Usage
const player = new AudioPlayer();
player.play('song.mp3');
player.play('video.mp4');
```

**When to Use**: Integrate third-party libraries, legacy code, external APIs

---

### 7. Bridge
**Problem**: Abstraction and implementation should vary independently

**Solution**: Separate abstraction from implementation

```typescript
// Implementation interface
interface Device {
  isEnabled(): boolean;
  enable(): void;
  disable(): void;
  getVolume(): number;
  setVolume(volume: number): void;
}

// Concrete implementations
class TV implements Device {
  private on: boolean = false;
  private volume: number = 30;
  
  isEnabled(): boolean { return this.on; }
  enable(): void { this.on = true; }
  disable(): void { this.on = false; }
  getVolume(): number { return this.volume; }
  setVolume(volume: number): void { this.volume = volume; }
}

class Radio implements Device {
  private on: boolean = false;
  private volume: number = 50;
  
  isEnabled(): boolean { return this.on; }
  enable(): void { this.on = true; }
  disable(): void { this.on = false; }
  getVolume(): number { return this.volume; }
  setVolume(volume: number): void { this.volume = volume; }
}

// Abstraction
class RemoteControl {
  constructor(protected device: Device) {}
  
  togglePower(): void {
    if (this.device.isEnabled()) {
      this.device.disable();
    } else {
      this.device.enable();
    }
  }
  
  volumeUp(): void {
    this.device.setVolume(this.device.getVolume() + 10);
  }
  
  volumeDown(): void {
    this.device.setVolume(this.device.getVolume() - 10);
  }
}

// Refined abstraction
class AdvancedRemoteControl extends RemoteControl {
  mute(): void {
    this.device.setVolume(0);
  }
}

// Usage
const tv = new TV();
const tvRemote = new RemoteControl(tv);
tvRemote.togglePower();
tvRemote.volumeUp();

const radio = new Radio();
const advancedRemote = new AdvancedRemoteControl(radio);
advancedRemote.mute();
```

**When to Use**: Both abstraction and implementation need to be extensible

---

### 8. Composite
**Problem**: Treat individual objects and compositions uniformly

**Solution**: Tree structure where leaf and composite share interface

```typescript
// Component interface
interface FileSystemItem {
  getName(): string;
  getSize(): number;
  print(indent: string): void;
}

// Leaf
class File implements FileSystemItem {
  constructor(
    private name: string,
    private size: number
  ) {}
  
  getName(): string {
    return this.name;
  }
  
  getSize(): number {
    return this.size;
  }
  
  print(indent: string = ''): void {
    console.log(`${indent}- ${this.name} (${this.size}KB)`);
  }
}

// Composite
class Directory implements FileSystemItem {
  private children: FileSystemItem[] = [];
  
  constructor(private name: string) {}
  
  add(item: FileSystemItem): void {
    this.children.push(item);
  }
  
  remove(item: FileSystemItem): void {
    const index = this.children.indexOf(item);
    this.children.splice(index, 1);
  }
  
  getName(): string {
    return this.name;
  }
  
  getSize(): number {
    return this.children.reduce((sum, child) => sum + child.getSize(), 0);
  }
  
  print(indent: string = ''): void {
    console.log(`${indent}+ ${this.name}/`);
    this.children.forEach(child => child.print(indent + '  '));
  }
}

// Usage
const root = new Directory('root');
const home = new Directory('home');
const docs = new Directory('documents');

docs.add(new File('resume.pdf', 100));
docs.add(new File('photo.jpg', 500));
home.add(docs);
home.add(new File('.bashrc', 1));

root.add(home);
root.add(new File('README.md', 10));

root.print();
console.log(`Total size: ${root.getSize()}KB`);
```

**When to Use**: Tree structures, hierarchical data, part-whole relationships

---

### 9. Decorator
**Problem**: Add behavior to objects dynamically without modifying them

**Solution**: Wrap objects with decorator classes

```typescript
// Component interface
interface Coffee {
  cost(): number;
  description(): string;
}

// Concrete component
class SimpleCoffee implements Coffee {
  cost(): number {
    return 2;
  }
  
  description(): string {
    return 'Simple coffee';
  }
}

// Base decorator
abstract class CoffeeDecorator implements Coffee {
  constructor(protected coffee: Coffee) {}
  
  abstract cost(): number;
  abstract description(): string;
}

// Concrete decorators
class MilkDecorator extends CoffeeDecorator {
  cost(): number {
    return this.coffee.cost() + 0.5;
  }
  
  description(): string {
    return this.coffee.description() + ', milk';
  }
}

class SugarDecorator extends CoffeeDecorator {
  cost(): number {
    return this.coffee.cost() + 0.2;
  }
  
  description(): string {
    return this.coffee.description() + ', sugar';
  }
}

class WhipDecorator extends CoffeeDecorator {
  cost(): number {
    return this.coffee.cost() + 0.7;
  }
  
  description(): string {
    return this.coffee.description() + ', whip';
  }
}

// Usage
let coffee: Coffee = new SimpleCoffee();
console.log(`${coffee.description()}: $${coffee.cost()}`);

coffee = new MilkDecorator(coffee);
coffee = new SugarDecorator(coffee);
coffee = new WhipDecorator(coffee);
console.log(`${coffee.description()}: $${coffee.cost()}`);
// "Simple coffee, milk, sugar, whip: $3.4"
```

**When to Use**: Add responsibilities dynamically, alternative to subclassing

---

### 10. Facade
**Problem**: Complex system/library with difficult interface

**Solution**: Simple interface to complex subsystem

```typescript
// Complex subsystem
class VideoFile {
  constructor(public filename: string) {}
}

class AudioMixer {
  fix(video: VideoFile): void {
    console.log('Fixing audio...');
  }
}

class CodecFactory {
  extract(file: VideoFile): string {
    console.log('Extracting codec...');
    return 'h264';
  }
}

class BitrateReader {
  read(filename: string): string {
    console.log('Reading bitrate...');
    return '1080p';
  }
}

// Facade
class VideoConverter {
  convert(filename: string, format: string): void {
    console.log(`Converting ${filename} to ${format}`);
    
    const file = new VideoFile(filename);
    const codec = new CodecFactory().extract(file);
    const bitrate = new BitrateReader().read(filename);
    new AudioMixer().fix(file);
    
    console.log('Conversion complete!');
  }
}

// Usage
const converter = new VideoConverter();
converter.convert('video.mp4', 'avi');
// Client doesn't need to know about subsystem complexity
```

**When to Use**: Simplify complex libraries, provide clean API, layer separation

---

### 11. Flyweight
**Problem**: Many similar objects consuming too much memory

**Solution**: Share common state between objects

```typescript
// Flyweight (intrinsic state - shared)
class TreeType {
  constructor(
    private name: string,
    private color: string,
    private texture: string
  ) {}
  
  draw(canvas: any, x: number, y: number): void {
    console.log(`Drawing ${this.name} at (${x}, ${y})`);
  }
}

// Flyweight factory
class TreeFactory {
  private static treeTypes: Map<string, TreeType> = new Map();
  
  static getTreeType(name: string, color: string, texture: string): TreeType {
    const key = `${name}-${color}-${texture}`;
    
    if (!this.treeTypes.has(key)) {
      this.treeTypes.set(key, new TreeType(name, color, texture));
      console.log(`Creating new tree type: ${key}`);
    }
    
    return this.treeTypes.get(key)!;
  }
}

// Context (extrinsic state - unique)
class Tree {
  constructor(
    private x: number,
    private y: number,
    private type: TreeType
  ) {}
  
  draw(canvas: any): void {
    this.type.draw(canvas, this.x, this.y);
  }
}

// Forest
class Forest {
  private trees: Tree[] = [];
  
  plantTree(x: number, y: number, name: string, color: string, texture: string): void {
    const type = TreeFactory.getTreeType(name, color, texture);
    const tree = new Tree(x, y, type);
    this.trees.push(tree);
  }
  
  draw(canvas: any): void {
    this.trees.forEach(tree => tree.draw(canvas));
  }
}

// Usage
const forest = new Forest();

// Plant 1000 oak trees - only creates 1 TreeType object!
for (let i = 0; i < 1000; i++) {
  forest.plantTree(
    Math.random() * 1000,
    Math.random() * 1000,
    'Oak',
    'Green',
    'oak_texture.png'
  );
}
```

**When to Use**: Many objects, most state can be shared, memory optimization

---

### 12. Proxy
**Problem**: Control access to an object

**Solution**: Surrogate object controls access to real object

```typescript
// Subject interface
interface Image {
  display(): void;
}

// Real subject
class RealImage implements Image {
  constructor(private filename: string) {
    this.loadFromDisk();
  }
  
  private loadFromDisk(): void {
    console.log(`Loading image: ${this.filename}`);
    // Expensive operation
  }
  
  display(): void {
    console.log(`Displaying ${this.filename}`);
  }
}

// Proxy
class ProxyImage implements Image {
  private realImage: RealImage | null = null;
  
  constructor(private filename: string) {}
  
  display(): void {
    // Lazy loading
    if (!this.realImage) {
      this.realImage = new RealImage(this.filename);
    }
    this.realImage.display();
  }
}

// Usage
const image = new ProxyImage('photo.jpg');
// Image not loaded yet

image.display(); // Load and display
image.display(); // Just display (already loaded)
```

**Types of Proxies**:
- **Virtual Proxy**: Lazy initialization
- **Protection Proxy**: Access control
- **Remote Proxy**: Network communication
- **Caching Proxy**: Cache results

**When to Use**: Lazy loading, access control, logging, caching

---

## 🎭 BEHAVIORAL PATTERNS

### 13. Chain of Responsibility
**Problem**: Pass request through chain of handlers

**Solution**: Each handler decides to process or pass to next

```typescript
// Handler interface
abstract class SupportHandler {
  private nextHandler: SupportHandler | null = null;
  
  setNext(handler: SupportHandler): SupportHandler {
    this.nextHandler = handler;
    return handler;
  }
  
  handle(request: SupportRequest): void {
    if (this.canHandle(request)) {
      this.processRequest(request);
    } else if (this.nextHandler) {
      this.nextHandler.handle(request);
    } else {
      console.log('No handler available for this request');
    }
  }
  
  abstract canHandle(request: SupportRequest): boolean;
  abstract processRequest(request: SupportRequest): void;
}

class SupportRequest {
  constructor(
    public level: 'basic' | 'intermediate' | 'advanced',
    public description: string
  ) {}
}

// Concrete handlers
class Level1Support extends SupportHandler {
  canHandle(request: SupportRequest): boolean {
    return request.level === 'basic';
  }
  
  processRequest(request: SupportRequest): void {
    console.log(`Level 1 handling: ${request.description}`);
  }
}

class Level2Support extends SupportHandler {
  canHandle(request: SupportRequest): boolean {
    return request.level === 'intermediate';
  }
  
  processRequest(request: SupportRequest): void {
    console.log(`Level 2 handling: ${request.description}`);
  }
}

class Level3Support extends SupportHandler {
  canHandle(request: SupportRequest): boolean {
    return request.level === 'advanced';
  }
  
  processRequest(request: SupportRequest): void {
    console.log(`Level 3 handling: ${request.description}`);
  }
}

// Usage
const level1 = new Level1Support();
const level2 = new Level2Support();
const level3 = new Level3Support();

level1.setNext(level2).setNext(level3);

level1.handle(new SupportRequest('basic', 'Password reset'));
level1.handle(new SupportRequest('advanced', 'Database corruption'));
```

**When to Use**: Multiple handlers for request, handler determined at runtime

---

### 14. Command
**Problem**: Encapsulate requests as objects

**Solution**: Turn requests into standalone objects

```typescript
// Command interface
interface Command {
  execute(): void;
  undo(): void;
}

// Receiver
class Light {
  turnOn(): void {
    console.log('Light is ON');
  }
  
  turnOff(): void {
    console.log('Light is OFF');
  }
}

// Concrete commands
class LightOnCommand implements Command {
  constructor(private light: Light) {}
  
  execute(): void {
    this.light.turnOn();
  }
  
  undo(): void {
    this.light.turnOff();
  }
}

class LightOffCommand implements Command {
  constructor(private light: Light) {}
  
  execute(): void {
    this.light.turnOff();
  }
  
  undo(): void {
    this.light.turnOn();
  }
}

// Invoker
class RemoteControl {
  private history: Command[] = [];
  
  executeCommand(command: Command): void {
    command.execute();
    this.history.push(command);
  }
  
  undo(): void {
    const command = this.history.pop();
    if (command) {
      command.undo();
    }
  }
}

// Usage
const light = new Light();
const remote = new RemoteControl();

remote.executeCommand(new LightOnCommand(light));
remote.executeCommand(new LightOffCommand(light));
remote.undo(); // Turns light back on
```

**When to Use**: Undo/redo, transaction systems, queue operations

---

### 15-23. More Behavioral Patterns

Due to space, here's a quick reference for remaining patterns:

**Iterator**: Traverse collection without exposing structure
**Mediator**: Reduce dependencies between communicating objects
**Memento**: Save/restore object state (checkpoints)
**Observer**: Notify multiple objects of state changes (pub/sub)
**State**: Change behavior when internal state changes
**Strategy**: Define family of algorithms, make them interchangeable
**Template Method**: Define skeleton, let subclasses override steps
**Visitor**: Add operations without modifying classes
**Interpreter**: Grammar representation and interpretation

---

## 🎯 Pattern Selection Guide

### When You Need...
- **Create complex objects** → Builder
- **Clone expensive objects** → Prototype
- **Only one instance** → Singleton (or DI)
- **Create object families** → Abstract Factory
- **Incompatible interfaces** → Adapter
- **Simplify complex system** → Facade
- **Add behavior dynamically** → Decorator
- **Treat tree uniformly** → Composite
- **Control access** → Proxy
- **Save memory** → Flyweight
- **Undo/redo** → Command + Memento
- **Notify many objects** → Observer
- **Change algorithms** → Strategy
- **State-dependent behavior** → State

## ⚠️ Anti-Patterns to Avoid

### 1. Pattern Overuse
```typescript
// ❌ BAD: Over-engineered for simple use case
class SimpleMathOperationFactoryBuilderSingleton {
  // Just add two numbers!
}

// ✅ GOOD: Simple solution
function add(a: number, b: number): number {
  return a + b;
}
```

### 2. Premature Optimization
Don't apply patterns "just in case". Apply when you have the problem.

### 3. Golden Hammer
Not every problem needs a design pattern. Sometimes simple code is best.

## 📖 Resources

### Books
- **Design Patterns** - Gang of Four (Essential)
- **Head First Design Patterns** - Freeman (Easier intro)
- **Refactoring to Patterns** - Kerievsky

### Websites
- [Refactoring Guru](https://refactoring.guru/design-patterns) - Best visual guide
- [Source Making](https://sourcemaking.com/design_patterns)

---

**Remember**: Patterns are tools, not rules. Use them to solve problems, not to show off. 🛠️
