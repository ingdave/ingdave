<p align="center">
  <img width="50%" height="350" src="https://user-images.githubusercontent.com/74038190/240906093-9be4d344-6782-461a-b5a6-32a07bf7b34e.gif">
  <img width="40%" height="350" alt="GIF" src="https://github.com/abhisheknaiidu/abhisheknaiidu/blob/master/code.gif?raw=true">
</p>

```js
import SoftwareDeveloper from 'ingDave';

class Bio extends SoftwareDeveloper {
  readonly name     = 'David Tejada';
  readonly title    = 'Software Engineer';
  readonly location = 'Medellín, COL';
}

class Skills extends SoftwareDeveloper {
  readonly languages = ['Java', 'JavaScript', 'Python', 'TypeScript', 'PHP'] as const;
  readonly frontend  = ['React', 'Next.js', 'Angular', 'Tailwind CSS', 'Bootstrap', 'Gsap'] as const;
  readonly backend   = ['Node.js', 'Express','Laravel'] as const;
  readonly databases = ['PostgreSQL', 'MySQL'] as const;
  readonly tools     = ['Git', 'Github', 'Docker'] as const;
}

export { Bio, Skills };
```
